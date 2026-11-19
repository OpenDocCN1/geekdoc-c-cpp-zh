(0,0) in dom $f \cap \text{dom } f$ where $d_H f((0,0); (x,y))$ does not exist, but $d_H f((0,0); (x,y)) = 0$ for all $(x,y) \in \text{dom } f$.

The next theorem generalizes the important property (4.1) of Theorem 4.1.

# **Theorem 4.10.** Let $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ be a convex function, $\text{dom } f \neq \emptyset$.

+   (i) For each $x \in \text{dom } f$, $\forall y \in \mathbb{R}^n, d_H f(x; y - x) \le f(y) - f(x)$ (4.28)

except when $\text{dom } f = \{x\}$ and $y = x$ for which $d_H f(x; 0) = +\infty > 0$.

+   (ii) For each $x \in \text{ri}(\text{dom } f)$ and all $v \in S(\text{dom } f)$,

$d_H f(x; v) = \lim_{\substack{t \downarrow 0 \\ w \in S(\text{dom } f) \to v}} \frac{f(x + tw) - f(x)}{t}$ (4.29)

is finite.

Proof. (i) For $y \in \mathbb{R}^n, 0 < t < 1$, and $z \neq y$, by convexity of $f$,

$\frac{f(x + t(z - x)) - f(x)}{t} \le f(z) - f(x)$.

If $y = x$, $\|x + t(z - x)) - x\| = \|t(z - x)\| > 0$ and if $y \neq x$, $(x + t(z - x)) - x\| \ge t\|y - x\| - t\|z - y\|$ that becomes strictly positive as $z \to y$. Therefore, as $t \to 0$ and $z \to y$, $x + t(z - x) \neq x$ and

$d_H f(x; y - x) = \liminf_{\substack{t \downarrow 0 \\ z \to y, z \to x}} \frac{f(x + t(z - x)) - f(x)}{t} \le \liminf_{z \to y} f(z) - f(x)$.

By Lemma 7.2 of Chapter 2, $\liminf_{z \to y} f(z) \le f(y)$ except in the case where $\text{dom } f = \{x\}$ and $y = x$.

+   (ii) From the previous section when $f$ is restricted to $\text{aff}(\text{dom } f)$.

# 4.4 Semiconvex Functions and Hadamard Semidifferentiability

In order to make this book in tune with the ongoing modern research, we complete this section on convexity by introducing semiconcave functions that play a key role in the study of the Hamilton-Jacobi equations and in optimal control problems (see, for instance, the book of P. CANNARSA and C. SINESTRARI [1]). As in the case of the notion of concavity, a function is semiconcave if $-f$ is semiconcave and vice versa. It turns out that semiconvex functions are Hadamard semidifferentiable. Moreover, the Hadamard semidifferentiability of a semiconvex function coincides with the generalized directional derivative (3.38) briefly introduced in section 3.5.

In its simplest form function $f : \mathbb{R}^n \to \mathbb{R}$ is semiconvex on a convex subset $U$ of $\mathbb{R}^n$ if there exists a constant $c > 0$ such that $f(x + c\|x\|^2$ is convex in $U$. This yields, for all $x, y \in U$ and all $\lambda \in [0, 1]$,

$f(\lambda x + (1 - \lambda)y - \lambda f(x) - (1 - \lambda)f(y) \le \lambda(1 - \lambda)c\|x - y\|^2$. (4.30)

If $f$ is continuous and semiconvex in $\mathbb{R}^n$, then the function

$f_c(x) \stackrel{\text{def}}{=} f(x) + c\|x\|^2$ (4.31)