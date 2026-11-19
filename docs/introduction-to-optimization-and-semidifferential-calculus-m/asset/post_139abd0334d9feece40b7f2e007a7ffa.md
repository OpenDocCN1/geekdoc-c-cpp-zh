
Then $f$ is convex and even strictly convex. As for the second case, as the symmetrized matrix
$$
A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, \quad \frac{A + A^T}{2} = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}
$$

is not a diagonal matrix, consider the quadratic form
$$
\frac{A + A^T}{2} \cdot v = 2v_1^2 + 8v_1v_2 + v_2^2
$$
$$
= (v_2 + 4v_1)^2 - 16v_1^2 + 2v_1^2
$$
$$
= (v_2 + 4v_1)^2 - 14v_1^2
$$

For $v_2 + 4v_1 = 0$ and $v_1 \neq 0$, $\frac{A+A^T}{2} \nsucccurlyeq 0$, (it is sufficient to choose $v_1 = 1$ and $v_2 = -4$). Therefore, the associated function $f$ is not convex. $\square$

## Exercise 10.9

Let $A$ be a symmetric $n \times n$ positive definite matrix and $b$ a vector of $\mathbb{R}^n$. Prove that the function
$$
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n
$$
is strongly convex on $\mathbb{R}^n$.

Answer. Since $A$ is positive definite, by Lemma 5.1 of Chapter 2, there exists $\alpha > 0$ such that for all $v \in \mathbb{R}^n$, $Av \cdot v \ge \alpha \|v\|^2$. The function $f$ is convex from part (i) of the previous exercise. Moreover, from the previous computation with $\lambda = 1/2$,
$$
f\left(\frac{x+y}{2}\right) - \frac{1}{2}f(x) - \frac{1}{2}f(y) = -\frac{1}{4} A(x-y) \cdot (x-y) \le -\frac{\alpha}{4} \|x-y\|^2
$$
and $f$ is strongly convex. $\square$

## Exercise 10.10

Find and justify the Fenchel–Legendre transforms of the following functions: (i) $f(x) = a \cdot x + b$,
$$
f^*(x^*) = \begin{cases} -b, & \text{if } x^* = a \\ +\infty, & \text{if } x^* \neq a \end{cases} \quad \text{and} \quad f^{**}(x) = a \cdot x + b = f(x);
$$
and (ii) $f(x) = \|x\|$,
$$
f^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \\ +\infty, & \text{if } \|x^*\| > 1 \end{cases} \quad \text{and} \quad f^{**}(x) = \|x\| = f(x).
$$

Answer. (i) Given $x^*$ and $x$,
$$
x^* \cdot x - (a \cdot x + b) = (x^* - a) \cdot x - b
$$
$$
\Rightarrow f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - (a \cdot x + b) = \begin{cases} -b, & \text{if } x^* = a \\ +\infty, & \text{if } x^* \neq a. \end{cases}
$$

Then
$$
x \cdot x^* - f^*(x^*) = \begin{cases} x \cdot a + b, & \text{if } x^* = a \\ -\infty, & \text{if } x^* \neq a. \end{cases}
$$
$$
\Rightarrow f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = x \cdot a + b.
$$

(ii) For $f(x) = \|x\|$ and $x^*$, consider the expression $x^* \cdot x - \|x\|$. For $\|x^*\| \le 1$,
$$
x^* \cdot x - \|x\| \le \|x^*\| \|x\| - \|x\| \le \|x\| - \|x\| = 0 \Rightarrow \sup_{x \in \mathbb{R}^n} x^* \cdot x - \|x\| \le 0
$$

and $x^* = x/\|x\|$ achieves the maximum 0. If $\|x^*\| > 1$, choose the sequence $x_n = n x^*/\|x^*\|$:
$$
x^* \cdot x_n - \|x_n\| = x^* \cdot n \frac{x^*}{\|x^*\|} - n = n (\|x^*\| - 1) \to +\infty
$$
$$
\Rightarrow f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - \|x\| = +\infty
$$
$$
\Rightarrow f^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \\ +\infty, & \text{if } \|x^*\| > 1. \end{cases}
$$

Then,
$$
f^{**}(x) = x \cdot x^* - f^*(x^*) = \begin{cases} x \cdot x^*, & \text{if } \|x^*\| \le 1 \\ -\infty, & \text{if } \|x^*\| > 1 \end{cases}
$$
$$
f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{x \in \mathbb{R}^n, \|x^*\| \le 1} x \cdot x^* = \|x\| = f(x).
$$

## Exercise 10.11

Consider the function
$$
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x,
$$
where $A$ is an $n \times n$ symmetric matrix and $b \in \mathbb{R}^n$. Find and justify the Fenchel–Legendre transform when $A$ is (i) positive definite and (ii) positive semidefinite.

Answer. (i) By definition,
$$
f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - \left( \frac{1}{2} A x \cdot x + b \cdot x \right) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right).
$$

For $A > 0$, we have shown in Exercise 10.8(ii) and (iii) of Chapter 2 that there exists a unique solution $\hat{x}$ that satisfies the equation $A\hat{x} + b - x^* = 0$. Since $A$ is invertible, $\hat{x} = -A^{-1}(b - x^*)$ and
$$
f^*(x^*) = \frac{1}{2} A^{-1}(x^* - b) \cdot (x^* - b).
$$

(ii) If $A \ge 0$, we have seen in Exercise 10.8(ii) that the necessary and sufficient condition that $\hat{x}$ be a minimizer is that $\hat{x}$ satisfies the equation $A\hat{x} + b - x^* = 0$, that is, the points that belong to the set
$$
A^{-1}(x^* - b) \stackrel{\text{def}}{=} \{z \in \mathbb{R}^n : Az + b - x^* = 0\}.
$$

Thus, for all $x^*$ of the form $x^* = Ay + b$,
$$
\inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = -\frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n
$$
$$
\Rightarrow f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n.
$$

It is readily seen that this function is well defined. In fact, if there exist $y_1$ and $y_2$ such that $Ay_1 + b = x^* = Ay_2 + b$, then $Ay_1 = Ay_2$ and, by symmetry of $A$,
$$
f^*(Ay_1 + b) = \frac{1}{2} (Ay_1) \cdot y_1 = \frac{1}{2} (Ay_2) \cdot y_1 = \frac{1}{2} y_2 \cdot Ay_1 = \frac{1}{2} y_2 \cdot Ay_2 = f^*(Ay_2 + b).
$$

If $A^{-1}(x^* - b) = \varnothing$, that is, $b - x^* \notin \text{Im } A = [\text{Ker } A^\top]^\perp = [\text{Ker } A]^\perp$, let $p$ be the projection of $b - x^*$ onto the linear subspace Ker A that is a solution of the minimization problem
$$
\inf_{z \in \text{Ker } A} \|z - (b - x^*)\|^2.
$$

There exists a solution since the function is continuous and has the growth property at infinity, and $U = \text{Ker } A$ is closed. The minimizer $p \in \text{Ker } A$ is unique since the function is strictly convex over the convex set Ker A. Moreover, for all $z \in \text{Ker } A$,
$$
0 \le \|z - (b - x^*)\|^2 - \|p - (b - x^*)\|^2 = (z + p - 2(b - x^*)) \cdot (z - p).
$$

Substitute $z = p \pm th$ for $t > 0$ and $h \in \text{Ker } A$ in the above inequality. Divide by $t$,
$$
0 \le 2(p \pm th - (b - x^*)) \cdot (\pm h).
$$

As $t$ goes to 0,
$$
0 \le \pm (p - (b - x^*)) \cdot h \Rightarrow \forall h \in \text{Ker } A, \quad (p - (b - x^*)) \cdot h = 0. \quad (1.1)
$$

Since $b - x^* \notin [\text{Ker } A]^\perp$, this last inequality yields $p \neq 0$. Now, choose the sequence $x_n = -np$ for which $Ax_n = -nAp = 0$. From identity (1.1) with $h = p$, we get
$$
\frac{1}{2} A x_n \cdot x_n + (b - x^*) \cdot x_n = -n(b - x^*) \cdot p = -n \|p\|^2 \to -\infty
$$
$$
\Rightarrow \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = -\infty.
$$

We conclude that
$$
f^*(x^*) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = +\infty
$$

for all $x^*$ such that $A^{-1}(x^* - b) = \varnothing$.

To summarize,
$$
f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n
$$
$$
f^*(x^*) = +\infty, \quad \forall x^* \notin \text{Im } A + b.
$$

For the double transform,
$$
f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{y \in \mathbb{R}^n} x \cdot (Ay + b) - \frac{1}{2} (Ay) \cdot y = \frac{1}{2} (Ax) \cdot x + b \cdot x.
$$

## Exercise 10.12

The infimum convolution of two proper functions for the infimum $f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ is defined as
$$
(f \square g)(x) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x-y) + g(y)]. \tag{1.2}
$$

- (i) Find the Fenchel–Legendre transform of $f \square g$.
- (ii) Prove that $f \square g$ is convex if $f$ and $g$ are convex.
- (iii) Compute $f \square g$ for $f(x) = \|x\|_{\mathbb{R}^n}$ and $g = I_U$, the indicator function of the nonempty set $U \subset \mathbb{R}^n$.

Answer. (i) It is a matter of rewriting things. Indeed
$$
(f \square g)^*(x^*) \stackrel{\text{def}}{=} \sup_x \left( x^* \cdot x - \inf_y [f(x-y) + g(y)] \right)
$$
$$
= \sup_x \sup_y [x^* \cdot x - f(x-y) - g(y)]
$$
$$
= \sup_x \sup_y [x^* \cdot (x-y) - f(x-y) + x^* \cdot y - g(y)]
$$
$$
= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot (x-y) - f(x-y)] \right)
$$
$$
= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot x - f(x)] \right) = g^*(x^*) + f^*(x^*).
$$
