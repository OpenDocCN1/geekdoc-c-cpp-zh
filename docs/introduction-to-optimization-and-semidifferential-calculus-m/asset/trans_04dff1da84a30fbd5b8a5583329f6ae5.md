

(ii) 如果 \( S = \varnothing \)，则 \( S = \varnothing \times X_0 \times Y_0 \)。如果存在 \( (x_0, y_0) \in S \)，则
\[
v^+ = \inf_{x \in X} \sup_{y \in Y} G(x, y) \le \sup_{y \in Y} G(x_0, y) \le G(x_0, y_0)
\]
\[
G(x_0, y_0) \le \inf_{x \in X} G(x, y_0) \le \sup_{y \in Y} \inf_{x \in X} G(x, y) = v^- \le v^+
\]
\[
\Rightarrow v^+ = \sup_{y \in Y} G(x_0, y) = G(x_0, y_0) = \inf_{x \in X} G(x, y_0) = v^- ,
\]

and, by the definitions of \( X_0 \) and \( Y_0 \), \( (x_0, y_0) \in X_0 \times Y_0 \). Hence \( S \subset X_0 \times Y_0 \)

(iii) 如果 \( X_0 \times Y_0 = \varnothing \)，由 (ii) 可得 \( S = \varnothing \)。如果 \( X_0 \times Y_0 \neq \varnothing \) 且 \( v^+ = v^- \)，则对所有 \( (x_0, y_0) \in X_0 \times Y_0 \)，
\[
G(x_0, y_0) \le \sup_{y \in Y} G(x_0, y) = v^+ = v^- = \inf_{x \in X} G(x, y_0) \le G(x_0, y_0)
\]
\[
\Rightarrow \sup_{y \in Y} G(x_0, y) = G(x_0, y_0) = \inf_{x \in X} G(x, y_0)
\]
\[
\Rightarrow \forall x \in X, \forall y \in Y, \quad G(x_0, y) \le G(x_0, y_0) \le G(x, y_0)
\]

and \( (x_0, y_0) \) is a saddle point of \( G \) and \( X_0 \times Y_0 \subset S \).

(iv) From (i), (ii), and (iii). \(\square\)

## 定理 7.7. 设 \( G : \mathbb{R}^N \times \mathbb{R}^N \to \mathbb{R} \)，\( N \ge 1 \) 为整数，且 \( X \subset \mathbb{R}^n \) 和 \( Y \subset \mathbb{R}^N \) 为两个非空凸集，满足以下假设：

- (a) 对每个 \( y \in Y \)，\( x \mapsto G(x, y) \) 在 \( \mathbb{R}^n \) 上半可微且在 \( X \) 上凸；
- (b) 对每个 \( x \in X \)，\( y \mapsto G(x, y) \) 在 \( \mathbb{R}^N \) 上半可微且在 \( Y \) 上凹。

则以下等价：

- (i) \( G \) 在 \( X \times Y \) 上有一个鞍点：存在 \( (\hat{x}, \hat{y}) \in X \times Y \)，使得
  \[
  \forall x \in X, \forall y \in Y, \quad G(\hat{x}, y) \le G(\hat{x}, \hat{y}) \le G(x, \hat{y}); \quad (7.71)
  \]

- (ii) 存在 \( (\hat{x}, \hat{y}) \in X \times Y \)，使得
  \[
  \forall x \in X, dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \ge 0 \text{ 且 } \forall y \in Y, dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \le 0. \quad (7.72)
  \]

证明. (i) \(\Rightarrow\) (ii). 如果 \( (\hat{x}, \hat{y}) \in X \times Y \) 是 \( G \) 在 \( X \times Y \) 上的鞍点，则
\[
-\inf_{y \in Y} G(\hat{x}, y) = \sup_{y \in Y} G(\hat{x}, y) = G(\hat{x}, \hat{y}) = \inf_{x \in X} G(x, \hat{y}).
\]

由于映射 \( x \mapsto G(x, \hat{y}) \) 在 \( \mathbb{R}^n \) 上半可微且在 \( X \) 上凸，
\[
\forall x \in X, \quad dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \ge 0
\]

由定理 3.4 或其推广版定理 3.5。类似地，由于映射 \( y \mapsto -G(\hat{x}, y) \) 在 \( \mathbb{R}^N \) 上半可微且在 \( Y \) 上凸，
\[
\forall y \in Y, \quad -dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \le 0
\]

由同一定理。

(ii) \(\Rightarrow\) (i) 给定一个在凸集 \(U\) 上凸的半可微函数，
\(\forall \varepsilon, 0 < \varepsilon < 1, \forall x, y \in U, f(x + \varepsilon(y - x)) \leq f(x) + \varepsilon[f(y) - f(x)]\)
\(\Rightarrow \frac{f(x + \varepsilon(y - x)) - f(x)}{\varepsilon} \leq [f(y) - f(x)] \Rightarrow df(x; y - x) \leq f(y) - f(x)\)
\(\forall x, y \in U, f(y) \geq f(x) + df(x; y - x).\)

因此，对所有 \(x \in X\)，
\(G(\hat{x}, \hat{y}) \geq G(\hat{x}, \hat{y}) + dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \geq G(\hat{x}, \hat{y})\)

对所有 \(y \in Y\)，
\(-G(\hat{x}, y) \geq -G(\hat{x}, \hat{y}) - dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \geq -G(\hat{x}, \hat{y}).\)

由上述两个不等式，
\(\forall (x, y) \in X \times Y, G(\hat{x}, y) \leq G(\hat{x}, \hat{y}) \leq G(x, \hat{y})\)

且按定义，\((\hat{x}, \hat{y})\) 是 \(G\) 在 \(X \times Y\) 上的鞍点。

## 7.5 Fenchel 原问题与对偶问题及拉格朗日

如在 (7.63) 中所见，与 inf sup 问题一致的原问题与博弈的上值概念相关；sup inf 问题
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \quad (7.73)
\]
与博弈的下值相关。一般地，
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \leq \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu). \quad (7.74)
\]

对于 LP 问题，如在定理 7.5 中所见，当 \(U \neq \varnothing\) 时，两个值相等。当它们有限时，存在鞍点；当它们等于 \(-\infty\) 时，对应于无界且无最小化解的 \(U\)；当它们等于 \(+\infty\) 时，\(U\) 为空且问题无可行解。

回顾我们在 (7.34) 中已证明
\[
I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu] \quad (7.75)
\]
并且
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = q \cdot x + I_U(x)
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} q \cdot x + I_U(x)
\]
\[
= - \sup_{x \in \mathbb{R}^n} -q \cdot x - I_U(x) = -I_U^*(-q).
\]

根据第 2 章示例 9.2，\(f(x) = q \cdot x\) 的 Fenchel–Legendre 变换为
\[
f^*(x^*) = \begin{cases} 0, & \text{if } x^* = q, \\ +\infty, & \text{if } x^* \neq q. \end{cases}
\]

因此，对于 \(U \neq \varnothing\)，
\[
\inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = -I_U^*(-q)
\]
\[
= - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)]
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)] = - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)]
\]

我们认识到这是第 2 章的 Fenchel 原问题与对偶问题。假设 \(U \neq \varnothing\) 是必要的。否则，我们将有 \(I_U^*(x^*) = -\infty\)，且对于 \(x^* \neq -q\)，和 \(f^*(-x^*) + I_U^*(x^*) = +\infty + (-\infty)\) 将是不确定的。

为了将定理 7.5 的结果与第 2 章定理 9.7 的 Fenchel 原问题与对偶问题\(^{17}\) 联系起来，我们现在用拉格朗日乘数来表示指示函数 \(I_U\) 及其 Fenchel–Legendre 变换。幸运的是，这作为定理 7.5(i) 的推论得出。

### 定理 7.8. 设 \(U\) 由 (7.21) 给定。如果 \(U \neq \varnothing\)，则支撑函数 \(\sigma_U = I_U^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 由以下给出

\[
\sigma_U(x^*) = \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \sup_{x \in \mathbb{R}^n} \tilde{\ell}(x, \lambda, \mu) = \sup_{x \in \mathbb{R}^n} \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \tilde{\ell}(x, \lambda, \mu)
\]
\[
= \begin{cases} 
\inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k,\ x^* = A^T \lambda + B^T \mu} (\alpha \cdot \lambda + \beta \cdot \mu), & \text{if } x^* \in A^T \mathbb{R}_+^m + B^T \mathbb{R}^k \\ 
+\infty, & \text{if } x^* \notin A^T \mathbb{R}_+^m + B^T \mathbb{R}^k 
\end{cases} \quad (7.76)
\]
\[
\tilde{\ell}(x, \lambda, \mu) =^{\text{def}} x^* \cdot x - (Ax - \alpha) \cdot \lambda - (Bx - \beta) \cdot \mu \quad (7.77)
\]
\[
\text{dom } \sigma_U = A^T \mathbb{R}_+^m + B^T \mathbb{R}^k. \quad (7.78)
\]

如果 \(x^* \in A^T \mathbb{R}_+^m + B^T \mathbb{R}^k\)，则存在 \(\hat{x} \in U\) 和 \((\hat{\lambda}, \hat{\mu}) \in \mathbb{R}_+^m \times \mathbb{R}^k\)，使得
\[
\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad \tilde{\ell}(x, \hat{\lambda}, \hat{\mu}) \leq \tilde{\ell}(\hat{x}, \hat{\lambda}, \hat{\mu}) \leq \tilde{\ell}(\hat{x}, \lambda, \mu), \quad (7.79)
\]
\[
\sigma_U(x^*) = \tilde{\ell}(\hat{x}, \hat{\lambda}, \hat{\mu}). \quad (7.80)
\]

证明. 这是一个针对上确界而非下确界的 LP 问题。在上确界的情况下，
\[
\sigma_U(x^*) = \sup_{x \in U} x^* \cdot x = - \inf_{x \in U} (-x^*) \cdot x
\]
结果由定理 7.5(i) 与 \(q = -x^*\) 得出。

