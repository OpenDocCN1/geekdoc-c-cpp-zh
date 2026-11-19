
(ii) If \( S = \varnothing \), then \( S = \varnothing \times X_0 \times Y_0 \). If there exists \( (x_0, y_0) \in S \), then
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

(iii) If \( X_0 \times Y_0 = \varnothing \), from (ii) \( S = \varnothing \). If \( X_0 \times Y_0 \neq \varnothing \) and if \( v^+ = v^- \), then for all \( (x_0, y_0) \in X_0 \times Y_0 \),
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

## Theorem 7.7. Let \( G : \mathbb{R}^N \times \mathbb{R}^N \to \mathbb{R} \), \( N \ge 1 \) an integer, and \( X \subset \mathbb{R}^n \) and \( Y \subset \mathbb{R}^N \) two nonempty convex sets with the following assumptions:

- (a) for each \( y \in Y \), \( x \mapsto G(x, y) \) is semidifferentiable on \( \mathbb{R}^n \) and convex on \( X \);
- (b) for each \( x \in X \), \( y \mapsto G(x, y) \) is semidifferentiable on \( \mathbb{R}^N \) and concave on \( Y \).

Then the following statements are equivalent:

- (i) \( G \) has a saddle point in \( X \times Y \): there exists \( (\hat{x}, \hat{y}) \in X \times Y \) such that
  \[
  \forall x \in X, \forall y \in Y, \quad G(\hat{x}, y) \le G(\hat{x}, \hat{y}) \le G(x, \hat{y}); \quad (7.71)
  \]

- (ii) there exists \( (\hat{x}, \hat{y}) \in X \times Y \) such that
  \[
  \forall x \in X, dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \ge 0 \text{ and } \forall y \in Y, dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \le 0. \quad (7.72)
  \]

Proof. (i) \(\Rightarrow\) (ii). If \( (\hat{x}, \hat{y}) \in X \times Y \) is a saddle point of \( G \) in \( X \times Y \), then
\[
-\inf_{y \in Y} G(\hat{x}, y) = \sup_{y \in Y} G(\hat{x}, y) = G(\hat{x}, \hat{y}) = \inf_{x \in X} G(x, \hat{y}).
\]

Since the map \( x \mapsto G(x, \hat{y}) \) is semidifferentiable on \( \mathbb{R}^n \) and convex on \( X \),
\[
\forall x \in X, \quad dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \ge 0
\]

by Theorem 3.4 or its general version Theorem 3.5. Similarly, since the map \( y \mapsto -G(\hat{x}, y) \) is semidifferentiable on \( \mathbb{R}^N \) and convex on \( Y \),
\[
\forall y \in Y, \quad -dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \le 0
\]

by the same theorem.

(ii) \(\Rightarrow\) (i) Given a semidifferentiable function convex on a convex \(U\),
\(\forall \varepsilon, 0 < \varepsilon < 1, \forall x, y \in U, f(x + \varepsilon(y - x)) \leq f(x) + \varepsilon[f(y) - f(x)]\)
\(\Rightarrow \frac{f(x + \varepsilon(y - x)) - f(x)}{\varepsilon} \leq [f(y) - f(x)] \Rightarrow df(x; y - x) \leq f(y) - f(x)\)
\(\forall x, y \in U, f(y) \geq f(x) + df(x; y - x).\)

As a result, for all \(x \in X\),
\(G(\hat{x}, \hat{y}) \geq G(\hat{x}, \hat{y}) + dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \geq G(\hat{x}, \hat{y})\)

and for all \(y \in Y\),
\(-G(\hat{x}, y) \geq -G(\hat{x}, \hat{y}) - dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \geq -G(\hat{x}, \hat{y}).\)

From the above two inequalities,
\(\forall (x, y) \in X \times Y, G(\hat{x}, y) \leq G(\hat{x}, \hat{y}) \leq G(x, \hat{y})\)

and, by definition, \((\hat{x}, \hat{y})\) is a saddle point of \(G\) in \(X \times Y\).

## 7.5 Fenchel Primal and Dual Problems and the Lagrangian

As we have seen in (7.63), the primal problem which coincides with the inf sup problem is related to the notion of upper value of the game; the sup inf problem
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \quad (7.73)
\]
is related to the lower value of the game. In general,
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \leq \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu). \quad (7.74)
\]

For the LP problem, we have seen in Theorem 7.5 that when \(U \neq \varnothing\), the two values are equal. When they are finite, we have a saddle point; when they are equal to \(-\infty\), it corresponds to an unbounded \(U\) without minimizing; when they are equal to \(+\infty\), \(U\) is empty and the problem is infeasible.

Recall that we have shown in (7.34) that
\[
I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu] \quad (7.75)
\]
and that
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = q \cdot x + I_U(x)
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} q \cdot x + I_U(x)
\]
\[
= - \sup_{x \in \mathbb{R}^n} -q \cdot x - I_U(x) = -I_U^*(-q).
\]

From Example 9.2 of Chapter 2, the Fenchel–Legendre transform of \(f(x) = q \cdot x\) is
\[
f^*(x^*) = \begin{cases} 0, & \text{if } x^* = q, \\ +\infty, & \text{if } x^* \neq q. \end{cases}
\]

As a result, for \(U \neq \varnothing\),
\[
\inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = -I_U^*(-q)
\]
\[
= - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)]
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)] = - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)]
\]

and we recognize the Fenchel primal and dual problems of Chapter 2. The assumption \(U \neq \varnothing\) is necessary. Otherwise, we would have \(I_U^*(x^*) = -\infty\) and, for \(x^* \neq -q\), the sum \(f^*(-x^*) + I_U^*(x^*) = +\infty + (-\infty)\) would be indefinite.

In order to relate the results of Theorem 7.5 with the Fenchel primal and dual problems\(^{17}\) of Theorem 9.7 of Chapter 2, we now express the indicator function \(I_U\) and its Fenchel–Legendre transform in terms of the Lagrange multipliers. Fortunately, this comes as a corollary to Theorem 7.5(i).

### Theorem 7.8. Let \(U\) be as specified by (7.21). If \(U \neq \varnothing\), the support function \(\sigma_U = I_U^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) is given by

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

If \(x^* \in A^T \mathbb{R}_+^m + B^T \mathbb{R}^k\), there exist \(\hat{x} \in U\) and \((\hat{\lambda}, \hat{\mu}) \in \mathbb{R}_+^m \times \mathbb{R}^k\) such that
\[
\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad \tilde{\ell}(x, \hat{\lambda}, \hat{\mu}) \leq \tilde{\ell}(\hat{x}, \hat{\lambda}, \hat{\mu}) \leq \tilde{\ell}(\hat{x}, \lambda, \mu), \quad (7.79)
\]
\[
\sigma_U(x^*) = \tilde{\ell}(\hat{x}, \hat{\lambda}, \hat{\mu}). \quad (7.80)
\]

Proof. This is the LP problem for a supremum instead of an infimum. In the case of the supremum,
\[
\sigma_U(x^*) = \sup_{x \in U} x^* \cdot x = - \inf_{x \in U} (-x^*) \cdot x
\]
and the results follow from Theorem 7.5(i) with \(q = -x^*\).
