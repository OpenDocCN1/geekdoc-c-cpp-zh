Proof. From Chapter 2, q has the growth property in R^n from Lemma 5.1 and Example 5.8. So, it has a nonempty lower section in R^n by Theorem 5.4. Finally, since q is continuous as a polynomial function and U = R^n is closed, there exists a minimizer x by Theorem 5.3. By Taylor's theorem (Theorem 2.6) applied to the function g(t) = q(x + t(x - x)), x in R^n, there exists alpha \in ]0, 1[ such that g(1) = g(0) + g'(0) + (1/2)g''(alpha). But g'(0) = (2Ax + a) . (x - x) and g''(alpha) = 2A(x - x) . (x - x). Therefore, q(x) = q(x) + (2Ax + a) . (x - x) + A(x - x) . (x - x). In particular, for all t > 0, 0 <= q(x +/- t(x - x)) - q(x) = +/- t(2Ax + a) . (x - x) + t^2 A(x - x) . (x - x) => 0 <= [q(x +/- t(x - x)) - q(x)] / t = +/- (2Ax + a) . (x - x) + tA(x - x) . (x - x). By letting t go to zero, +/- (2Ax + a) . (x - x) >= 0 and hence (2Ax + a) . (x - x) = 0 for all x in R^n. Thus, 2Ax + a = 0. Since A is positive definite, the solution x = -(1/2)A^-1 a is unique.

# Theorem 5.3. Assume that A is a symmetric n x n positive definite matrix.

+   (i) There exists r > 0 such that the map (A', a') -> f(A', a'): B_r(A) x B_r(a) -> R is well defined, concave, and Lipschitzian.

+   (ii) The function f is Hadamard differentiable at (A, a). For all B in Sym_n and b in R^n,
+   $$ d_H f(A, a; B, b) \stackrel{\text{def}}{=} \lim_{\substack{(W,u) \to (B,b) \\ \lambda \downarrow 0}} \frac{f(A + tW, a + tw) - f(A, a)}{t} $$
+   $$ = B x_0 + x_0 . b + b . x_0 = x_0 . x_0 + B . b + b . x_0, $$ (5.25)

where x_0 in R^n is the unique solution of the equation 2Ax_0 + a = 0.

+   (iii) Let the maps \bar{p} \mapsto (A_{\bar{p}}, p_{\bar{p}}): R^k \to Sym_n, and \bar{p} \mapsto a_{\bar{p}}(\bar{p}): R^k \to R^n be Hadamard semi-differentiable at \bar{p} and assume that A_{\bar{p}}(\bar{p}) is positive definite. Consider the function
+   $$ \bar{p} \mapsto \ell(\bar{p}) \stackrel{\text{def}}{=} f(A(\bar{p}), a(\bar{p})): R^k \to R. $$ (5.26)

Then for \bar{v} in R^k,
$$ d_H \ell(\bar{p}; \bar{v}) = d_H f(A(\bar{p}), a(\bar{p}); d_H A(\bar{p}; \bar{v}), d_H a(\bar{p}; \bar{v})) $$
$$ = x_0 \cdot x_0 \cdot d_H A(\bar{p}; \bar{v}) \cdot x_0 - d_H a(\bar{p}; \bar{v}), $$

where x_0 in R^n is the unique solution of the equation 2A(\bar{p})x_0 + a(\bar{p}) = 0.

Proof. The proof is similar to the one of Theorem 5.2 with the following changes. Since A is positive definite, there exists alpha > 0 such that for all x in R^n, Ax . x >= alpha ||x||^2. Therefore, for A' in Sym_n,
$$ A'x \cdot x = Ax \cdot x + (A' - A)x \cdot x $$
$$ \Rightarrow A'x \cdot x \ge Ax \cdot x - ||A' - A|| ||x||^2 \ge (\alpha - ||A' - A||) ||x||^2 > (\alpha / 2) ||x||^2 $$