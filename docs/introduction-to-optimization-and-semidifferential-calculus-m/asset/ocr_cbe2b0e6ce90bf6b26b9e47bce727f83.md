We conclude that

\(f^*(x^*) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = +\infty\)

for all \(x^*\) such that \(A^{-1}(x^* - b) = \varnothing\).

To summarize,

\(f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n\)
\(f^*(x^*) = +\infty, \quad \forall x^* \notin \text{Im } A + b.\)

For the double transform,

\(f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{y \in \mathbb{R}^n} x \cdot (Ay + b) - \frac{1}{2} (Ay) \cdot y = \frac{1}{2} (Ax) \cdot x + b \cdot x.\)

# Exercise 10.12

The infimum convolution of two proper functions for the infimum \(f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) is defined as

\((f \square g)(x) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x-y) + g(y)].\) (1.2)

+   (i) Find the Fenchel-Legendre transform of \(f \square g\).

+   (ii) Prove that \(f \square g\) is convex if \(f\) and \(g\) are convex.

+   (iii) Compute \(f \square g\) for \(f(x) = \|x\|_{\mathbb{R}^n}\) and \(g = I_U\), the indicator function of the nonempty set \(U \subset \mathbb{R}^n\).

Answer. (i) It is a matter of rewriting things. Indeed

\((f \square g)^*(x^*) \stackrel{\text{def}}{=} \sup_x \left( x^* \cdot x - \inf_y [f(x-y) + g(y)] \right)\)
\(= \sup_x \sup_y [x^* \cdot x - f(x-y) - g(y)]\)
\(= \sup_x \sup_y [\langle x^* \cdot (x-y) - f(x-y) \rangle + [x^* \cdot y - g(y)]]\)
\(= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot (x-y) - f(x-y)] \right)\)
\(= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot x - f(x)] \right) = g^*(x^*) + f^*(x^*).\)