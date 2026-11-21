on which we can apply the Picard–Lindelöf theorem, with the function $f$ defined by

```
$$f : (t, y) \in \mathbb{R} \times (\mathbb{R}^D)^n \longmapsto \left( \begin{array}{ c c c c c }
0 & \mathrm{I} & 0 & \dots & 0 \\
\vdots & \ddots & \ddots & \ddots & \vdots \\
\vdots &  & \ddots & \ddots & 0 \\
0 & \dots & 0 & \mathrm{I} & 0 \\
0 & \dots & \dots & 0 & 0
\end{array} \right) \left( \begin{array}{ c }
0 \\
\vdots \\
y + \\
\vdots \\
0 \\
\Phi(t, y)
\end{array} \right).$$
```

# 1.1.5. Inverse function theorem and implicit function theorem

Let us finish this review of differential calculus with some analysis tools that will prove to be useful in studying the behavior of numerical schemes that allows us to find approximations for the solutions of [1.1].

THEOREM 1.8 (Inverse Function Theorem).– Let \(\Omega \subset \mathbb{R}^D\) be an open set and \(f : \Omega \to \mathbb{R}^D\) a function of class \(C^1\). Let \(\bar{x} \in \Omega\), such that the Jacobian Matrix \(\nabla f(\bar{x}) \in \mathcal{M}_D(\mathbb{R})\) is invertible. There exists an open neighborhood \(\mathscr{V} \subset \mathbb{R}^D\) of \(\bar{x}\) and an open neighborhood \(\mathscr{W} \subset \mathbb{R}^D\) of \(f(\bar{x})\), such that

+   - \(f|_{\mathscr{V}}\) is a bijection of \(\mathscr{V}\) in \(\mathscr{W}\);
+   - the inverse mapping \(x \mapsto f^{-1}(x)\) is continuous on \(\mathscr{W}\);
+   - \(f^{-1}\) is, in fact, a function of class \(C^1\) on \(\mathscr{W}\) and \(\nabla(f^{-1})(f(x)) = [\nabla f(x)]^{-1}\).

PROOF.– Recall that, for \(f : x = (x_1, ..., x_D) \in \mathbb{R}^D \mapsto f(x) = (f_1(x), ..., f_D(x))\), the Jacobian matrix of \(f\) evaluated at point \(x\), denoted as \(\nabla f(x) \in \mathcal{M}_D(\mathbb{R})\), is defined as

```
$$\nabla f(x) = \left( \begin{array}{ c c c c }
\partial_{x_1} f_1(x) & \partial_{x_2} f_1(x) & \dots & \partial_{x_D} f_1(x) \\
\partial_{x_1} f_2(x) & \partial_{x_2} f_2(x) & \dots & \partial_{x_D} f_2(x) \\
\vdots & \vdots & \dots & \vdots \\
\partial_{x_1} f_D(x) & \partial_{x_2} f_D(x) & \dots & \partial_{x_D} f_D(x)
\end{array} \right).$$
```

This matrix identifies the derivative of \(f\) at point \(x\) as a linear mapping on \(\mathbb{R}^D\) because

```
$$f(x + h) = f(x) + \nabla f(x)h + |h|\epsilon(h), \text{ where } \lim_{|h| \to 0} \epsilon(h) = 0.$$
```