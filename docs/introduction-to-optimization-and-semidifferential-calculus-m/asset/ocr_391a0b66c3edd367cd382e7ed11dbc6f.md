(ii) If $\text{dom } f$ is not a singleton,

\[\forall x \in \mathbb{R}^n, \quad \liminf_{y \in \text{dom } f \to x} f(y) = \liminf_{y \to x} f(y) \le f(x), \quad (7.4)\]

where the liminf is with respect to elements $y \neq x$ in $\text{dom } f$ that go to $x$.

Proof. If $x \notin \text{dom } f, f(x) = +\infty$ and $\liminf_{y \to x} f(y) \le +\infty = f(x)$.

(i) If $\text{dom } f = \{x_0\}$ is a singleton, by definition of the liminf,

\[\lim_{y \to x_0, y \in B_\epsilon^c(x_0)} f(y) = +\infty\)

since $f(y) = +\infty$ for $y \neq x_0$.

(ii) If $\text{dom } f$ is not a singleton and $x \in \text{dom } f$, there exists $y_0 \in \text{dom } f, y_0 \neq x$, and, by convexity of $f$ and $\text{dom } f$, for all $0 < t < 1, x + t(y_0 - x) \in \text{dom } f, x + t(y_0 - x) \neq x$, and

\[\begin{aligned} f(x + t(y_0 - x)) \le f(x) + t[f(y_0) - f(x)] \implies \liminf_{t \to 0} f(x + t(y_0 - x)) \le f(x) \\ \implies \liminf_{y \to x} f(y) \le \liminf_{t \to 0} f(x + t(y_0 - x)) \le f(x). \end{aligned}\]

Moreover,

\[\begin{aligned} \inf_{y \in B_\epsilon^c(x)} f(y) = \inf_{y \in B_\epsilon^c(x) \cap \text{dom } f} f(y) \\ \implies \liminf_{y \to x} f(y) = \lim_{\epsilon \searrow 0} \inf_{y \in B_\epsilon^c(x) \cap \text{dom } f} f(y) = \liminf_{y \in \text{dom } f \to x} f(y). \end{aligned}\]

As for lsc functions (see Theorem 4.2), convex functions remain convex under several functional operations.

# **Theorem 7.4.** Let $U, \emptyset \neq U \subset \mathbb{R}^n$, be convex.

(i) (Jensen's inequality)$^{11}$ If $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ is convex on $U$, then

\[\forall m \ge 1, \quad f\left(\sum_{i=1}^m \lambda_i x_i\right) \le \sum_{i=1}^m \lambda_i f(x_i) \quad (7.5)\]

for all families of scalars $\{\lambda_i \in ]0, 1] : 1 \le i \le m, \sum_{i=1}^m \lambda_i = 1\}$ and points $\{x_i : 1 \le i \le m\}$ in $U$.

(ii) For all $f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ convex on $U$, the function

\[(f + g)(x) \stackrel{\text{def}}{=} f(x) + g(x), \quad \forall x \in U,\]

is convex on $U$.