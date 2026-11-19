
(ii) We need only show that

\[
df(A,a;B,b) = \min_{x \in E(A,a)} Bx \cdot x + b \cdot x. \tag{5.20}
\]

Then, from the Lipschitz continuity of \(f(A,a)\) (see Theorem 3.5 in Chapter 3),

\[
d_H f(A,a;B,b) = \min_{x \in E(A,a)} Bx \cdot x + b \cdot x.
\]

So, choose \(X = E\) and the function

\[
G(t,x) \stackrel{\text{def}}{=} [A + tB]x \cdot x + [a + tb] \cdot x, \quad \partial_t G(t,x) = Bx \cdot x + b \cdot x, \tag{5.21}
\]
\[
g(t) = f(A + tB, a + tb) \tag{5.22}
\]

and check the assumptions of Theorem 5.1. Assumption (H1) is verified by the Weierstrass theorem since the function \(G(t,x)\) is continuous on \(x\) and \(X = E\) is compact. Since \(\partial_t G(t,x) = Bx \cdot x + b \cdot x\) is independent of \(t\), assumptions (H2) and (H4) are verified. For any sequence \(\{t_n\}, t_n \to 0\), pick arbitrary points \(x_n \in X(t_n)\). Finally, since \(X\) is compact and \(X(t_n) \subset X\), there exists a subsequence \(\{x_{n_k}\}\) and a point \(x_0 \in X\) such that \(x_{n_k} \to x_0\) and \(t_{n_k} \to 0\). In particular, (H3) (ii) is verified since \(Bx_{n_k} \cdot x_{n_k} + b \cdot x_{n_k} \to Bx_0 \cdot x_0 + b \cdot x_0\). It remains to show that \(x_0 \in X(0)\). For each \(k\) and any \(x^0 \in X(0)\),

\[
\begin{aligned}
f(A + t_{n_k}B, a + t_{n_k}b) &= [A + t_{n_k}B]x_{n_k} \cdot x_{n_k} + [a + t_{n_k}b] \cdot x_{n_k} \\
&\le [A + t_{n_k}B]x^0 \cdot x^0 + [a + t_{n_k}b] \cdot x^0.
\end{aligned}
\]

By going to the limit,

\[
\begin{aligned}
Ax_0 \cdot x_0 + a \cdot x_0
&= \lim_{k \to \infty} [A + t_{n_k}B]x_{n_k} \cdot x_{n_k} + [a + t_{n_k}b] \cdot x_{n_k} \\
&\le \lim_{k \to \infty} [A + t_{n_k}B]x^0 \cdot x^0 + [a + t_{n_k}b] \cdot x^0 = Ax^0 \cdot x^0 + a \cdot x^0 = f(A,a) \\
&\Rightarrow \exists x_0 \in X, \text{ such that } Ax_0 \cdot x_0 + a \cdot x_0 \le f(A,a).
\end{aligned}
\]

As \(f(A,a)\) is the infimum, \(x_0 \in X(0)\) and the conclusions of Theorem 5.1 apply.

(iii) The formula follows from the chain rule for Hadamard semidifferentiable functions of Theorem 5.2.

Theorem 5.2 assumes that the set \(E\) is compact, but its conclusions hold under other sets of assumptions. As a second example involving a quadratic function over \(\mathbb{R}^n\), we shall need the following result that anticipates on Chapter 5.

## Lemma 5.1.

Let \(A\) be an \(n \times n\) positive definite matrix and \(a \in \mathbb{R}^n\). The problem

\[
\inf_{x \in \mathbb{R}^n} q(x), \quad q(x) \stackrel{\text{def}}{=} Ax \cdot x + a \cdot x \tag{5.23}
\]

has a unique minimizer \(\hat{x}\) that is the solution of the equation

\[
2A\hat{x} + a = 0. \tag{5.24}
\]

Proof. From Chapter 2, \(q\) has the growth property in \(\mathbb{R}^n\) from Lemma 5.1 and Example 5.8. So, it has a nonempty lower section in \(\mathbb{R}^n\) by Theorem 5.4. Finally, since \(q\) is continuous as a polynomial function and \(U = \mathbb{R}^n\) is closed, there exists a minimizer \(x\) by Theorem 5.3. By Taylor's theorem (Theorem 2.6) applied to the function \(g(t) = q(\hat{x} + t(x - \hat{x}))\), \(x \in \mathbb{R}^n\), there exists \(\alpha \in ]0, 1[\) such that \(g(1) = g(0) + g'(0) + \frac{1}{2}g''(\alpha)\). But \(g'(0) = (2A\hat{x} + a) \cdot (x - \hat{x})\) and \(g''(\alpha) = 2A(x - \hat{x}) \cdot (x - \hat{x})\). Therefore,

\[
q(x) = q(\hat{x}) + (2A\hat{x} + a) \cdot (x - \hat{x}) + A(x - \hat{x}) \cdot (x - \hat{x}).
\]

In particular, for all \(t > 0\),

\[
0 \le q(\hat{x} \pm t(x - \hat{x})) - q(\hat{x}) = \pm t(2A\hat{x} + a) \cdot (x - \hat{x}) + t^2 A(x - \hat{x}) \cdot (x - \hat{x})
\]

\[
\Rightarrow 0 \le \frac{q(\hat{x} \pm t(x - \hat{x})) - q(\hat{x})}{t} = \pm (2A\hat{x} + a) \cdot (x - \hat{x}) + tA(x - \hat{x}) \cdot (x - \hat{x}).
\]

By letting \(t\) go to zero, \(\pm (2A\hat{x} + a) \cdot (x - \hat{x}) \ge 0\) and hence \((2A\hat{x} + a) \cdot (x - \hat{x}) = 0\) for all \(x \in \mathbb{R}^n\). Thus, \(2A\hat{x} + a = 0\). Since \(A\) is positive definite, the solution \(\hat{x} = -\frac{1}{2}A^{-1}a\) is unique.

## Theorem 5.3.

Assume that \(A\) is a symmetric \(n \times n\) positive definite matrix.

- (i) There exists \(r > 0\) such that the map \((A', a') \mapsto f(A', a'): B_r(A) \times B_r(a) \to \mathbb{R}\) is well defined, concave, and Lipschitzian.

- (ii) The function \(f\) is Hadamard differentiable at \((A, a)\). For all \(B \in \mathrm{Sym}_n\) and \(b \in \mathbb{R}^n\),

\[
d_H f(A, a; B, b) \stackrel{\text{def}}{=} \lim_{\substack{(W,u) \to (B,b) \\ t \downarrow 0}} \frac{f(A + tW, a + tu) - f(A, a)}{t}
\]

\[
= B x_0 \cdot x_0 + b \cdot x_0, \tag{5.25}
\]

where \(x_0 \in \mathbb{R}^n\) is the unique solution of the equation \(2Ax_0 + a = 0\).

- (iii) Let the maps \(\bar{p} \mapsto (A_{\bar{p}}, a_{\bar{p}}): \mathbb{R}^k \to \mathrm{Sym}_n\), and \(\bar{p} \mapsto a_{\bar{p}}(\bar{p}): \mathbb{R}^k \to \mathbb{R}^n\) be Hadamard semi-differentiable at \(\bar{p}\) and assume that \(A_{\bar{p}}(\bar{p})\) is positive definite. Consider the function

\[
\bar{p} \mapsto \ell(\bar{p}) \stackrel{\text{def}}{=} f(A(\bar{p}), a(\bar{p})): \mathbb{R}^k \to \mathbb{R}. \tag{5.26}
\]

Then for \(\bar{v} \in \mathbb{R}^k\),

\[
d_H \ell(\bar{p}; \bar{v}) = d_H f(A(\bar{p}), a(\bar{p}); d_H A(\bar{p}; \bar{v}), d_H a(\bar{p}; \bar{v}))
\]

\[
= d_H A(\bar{p}; \bar{v}) x_0 \cdot x_0 + d_H a(\bar{p}; \bar{v}) \cdot x_0,
\]

where \(x_0 \in \mathbb{R}^n\) is the unique solution of the equation \(2A(\bar{p})x_0 + a(\bar{p}) = 0\).

Proof. The proof is similar to the one of Theorem 5.2 with the following changes. Since \(A\) is positive definite, there exists \(\alpha > 0\) such that for all \(x \in \mathbb{R}^n\), \(Ax \cdot x \ge \alpha \|x\|^2\). Therefore, for \(A' \in \mathrm{Sym}_n\),

\[
\begin{aligned}
A'x \cdot x &= Ax \cdot x + (A' - A)x \cdot x \\
&\Rightarrow A'x \cdot x \ge Ax \cdot x - \|A' - A\| \|x\|^2 \ge (\alpha - \|A' - A\|) \|x\|^2 > (\alpha / 2) \|x\|^2
\end{aligned}
\]

for all \(A'\) such that \(\|A' - A\| < \alpha/2\), that is, for all \(A'\) in the ball \(B_{\alpha/2}(A)\) of radius \(\alpha/2\) in \(A\). So, for all \(A' \in B_{\alpha/2}(A)\) and \(a' \in \mathbb{R}^n\), the infimum of the quadratic function \(A'x \cdot x + a' \cdot x\) has a unique minimizer \(x' \in \mathbb{R}^n\) that is the unique solution of \(2A'x + a' = 0\). So the map \((A', a') \mapsto f(A', a') : B_{\alpha/2}(A) \times \mathbb{R}^n \to \mathbb{R}\) is well defined. Moreover, for all \(a' \in B_{\alpha/2}(a)\),

\[
\begin{aligned}
2\alpha \|x'\|^2 &\le 2A'x' \cdot x' = -a' \cdot x' \le \|a'\| \|x'\| \\
\Rightarrow \|x'\| &\le \frac{1}{2\alpha} \|a'\| \le \frac{1}{2\alpha} (\|a\| + \|a - a'\|) < k \stackrel{\text{def}}{=} \frac{1}{2\alpha} \left( \|a\| + \frac{\alpha}{2} \right). \tag{5.27}
\end{aligned}
\]

Define \(X = \mathbb{R}^n\) and \(G(t,x) = [A + tB]x \cdot x + [a + tb] \cdot x\), where \(\tau > 0\) is chosen such that \(\tau \|B\| < \alpha/2\) in order to have \(A + tB \in B_{\alpha/2}(A)\) for all \(t, 0 \le t \le \tau\). As a result, \(X(t) = \{x_t\}\) is a singleton, the unique solution of the equation \(2[A + tB]x + [a + tb] = 0\).

- (i) For all \(\alpha, 0 < \alpha < 1\), \((A_1, a_1)\), \((A_2, a_2)\), and \(x \in E\),

\[
\begin{aligned}
[\alpha A_1 + (1 - \alpha)A_2]x \cdot x + [\alpha a_1 + (1 - \alpha)a_2] \cdot x \\
&= \alpha [A_1 x \cdot x + a_1 \cdot x] + (1 - \alpha) [A_2 x \cdot x + a_2 \cdot x] \\
&\ge \alpha \inf_{x \in E} [A_1 x \cdot x + a_1 \cdot x] + (1 - \alpha) \inf_{x \in E} [A_2 x \cdot x + a_2 \cdot x] \\
&\Rightarrow f(\alpha(A_1, a_1) + (1 - \alpha)(A_2, a_2)) \ge \alpha f(A_1, a_1) + (1 - \alpha) f(A_2, a_2)
\end{aligned}
\]

and the function is concave.

For \((B, b)\) and \((C, c)\) in \(B_{\alpha/2}(A) \times B_{\alpha/2}(a)\),

\[
\begin{aligned}
Bx \cdot x + b \cdot x &= (B - C)x \cdot x + (b - c) \cdot x + Cx \cdot x + c \cdot x \\
\Rightarrow Bx \cdot x + b \cdot x &\ge - \|B - C\| \|x\|^2 - \|b - c\| \|x\| + Cx \cdot x + c \cdot x \\
\Rightarrow Bx \cdot x + b \cdot x &\ge - \|B - C\| \|x\|^2 - \|b - c\| \|x\| + \inf_{x \in E} Cx \cdot x + c \cdot x.
\end{aligned}
\]

If \(x_B\) is the minimizing element for the infimum \(f(B, b)\), then

\[
\begin{aligned}
f(B, b) &= Bx_B \cdot x_B + b \cdot x_B \ge - \|B - C\| \|x_B\|^2 - \|b - c\| \|x_B\| + \inf_{x \in E} Cx \cdot x + c \cdot x \\
\Rightarrow f(C, c) - f(B, b) &\le \|x_B\|^2 \|B - C\| + \|x_B\| \|b - c\|.
\end{aligned}
\]

But from (5.27), \(\|x_B\| < k\) and

\[
f(C, c) - f(B, b) \le k^2 \|B - C\| + k \|b - c\|.
\]

By interchanging the roles of \((B, b)\) and \((C, c)\), we get \(f(B, b) - f(C, c) \le k^2 \|B - C\| + k \|c - b\|\) and \(|f(B, b) - f(C, c)| \le k^2 \|B - C\| + k \|c - b\|\).

- (ii) The proof is the same as the one of Theorem 5.2 by observing that all the \(X(t)\)'s, \(0 \le t \le \tau\), are contained in the compact ball \(\overline{B}_k(0)\). In addition, \(d_H f(A, a; B, b)\) is linear in \((B, b)\) since \(X(0)\) is a singleton. So \(f\) is Hadamard and Fréchet differentiable in \((A, a)\).

- (iii) The formula follows from the chain rule for Hadamard semidifferentiable functions of Theorem 3.4.
