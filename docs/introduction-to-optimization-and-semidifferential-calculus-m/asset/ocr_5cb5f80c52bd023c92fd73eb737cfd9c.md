Since a lim sup is involved, the elements of the sequence of quotients must also be different from h. If h = 0, we use the fact that x is not an isolated point of U; that is, for all r > 0, B'_r(x) ∩ U ≠ ∅. Choose the sequence t_n = 1/n and some x_n ∈ B'_{t_n}(x) ∩ U. By construction, x_n ≠ x and

$$0 \neq \left\| \frac{x_n - x}{t_n} \right\| < \frac{t_n^2}{t_n} = t_n \to 0 \Rightarrow \frac{x_n - x}{t_n} \to 0.$$

If h ≠ 0, the sequence {t_n} can be modified in such a way that (x_n - x)/t_n ≠ h. If (x_n - x)/t_n - h ≠ 0, keep t'_n = t_n. If (x_n - x)/t_n - h = 0, choose t'_n = (t_n - 1)(1/n) for which

$$\frac{x_n - x}{t'_n} - h = \frac{t_n}{t'_n} \left[ \frac{x_n - x}{t_n} - h \right] + \left( \frac{t_n}{t'_n} - 1 \right) h = \frac{1}{n} h \Rightarrow \frac{x_n - x}{t'_n} - h \neq 0 \text{ and } \frac{x_n - x}{t'_n} \to h.$$

As x is a local minimizer of f on U, there exists a neighborhood of x and hence a ball B_η(x) of radius η > 0 such that

$$\forall y \in U \cap B_\eta(x), f(y) \ge f(x).$$

Since x_n converges to x, there exists N > 0 such that

$$\forall n \ge N, x_n \in U \cap B_\eta(x) \Rightarrow \forall n \ge N, f(x_n) \ge f(x).$$

But

$$\frac{f(x + t_n \frac{x_n - x}{t_n}) - f(x)}{t_n} = \frac{f(x_n) - f(x)}{t_n} \ge 0$$

and since (x_n - x)/t_n ≠ h, as t_n ↘ 0 and (x_n - x)/t_n -> h, we get

$$\bar{d}_H f(x; h) \ge \limsup_{n \to \infty} \frac{f(x + t_n \frac{x_n - x}{t_n}) - f(x)}{t_n} \ge 0.$$

(ii) If x is an isolated point of U, then T_U(x) = {0} and, from Theorem 3.1 of Chapter 3, ∂̄_C f(x; 0) = ∂̄_H f(x; 0) = 0 since f is Lipschitzian at x. Otherwise, since f is Lipschitzian at x, by the same theorem, for all h ∈ R^n, ∂̄_C f(x; h) ≥ d_H f(x; h) and the result follows from part (i).

(iii) From Theorem 4.11 in section 4.4 of Chapter 3.

# 6.2 Dual Necessary Optimality Condition

From Theorem 6.1 or 6.2, the necessary optimality condition can be written as

$$T_U(x) \subset C_f(x)$$ (6.10)

which implies the dual necessary optimality condition

$$C_f(x)^* \subset T_U(x)^*$$ (6.11)