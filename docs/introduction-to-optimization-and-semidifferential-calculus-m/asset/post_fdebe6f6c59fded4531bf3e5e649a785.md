
then $f$ is of class $C^{(2)}$ on $U$,

\(\forall y \in U, \forall v, w \in \mathbb{R}^n, d^2 f(y; v; w) = d^2 f(y; w; v), \quad \partial_j(\partial_i f(y)) = \partial_i(\partial_j f(y)), \quad (3.66)\)

and the Hessian matrix $Hf(y)$ is symmetrical.

Proof of Theorem 3.11. Define

\(C_{s,t} \stackrel{\text{def}}{=} f(x+sv+tw) - f(x+sv) - f(x+tw) + f(x).\)

We give two different expressions of $C_{s,t}$. For $s > 0$ and $t > 0$ sufficiently small, $x, x+sv, x+sv+tw$ are in $U$. We have

\(C_{s,t} = g(x+tw) - g(x), \quad \text{where} \quad g(z) \stackrel{\text{def}}{=} f(z+sv) - f(z).\)

By Taylor's theorem (Theorem 2.6), using a first-order expansion, there exists $\alpha_1 \in ]0, 1[$ such that

\(C_{s,t} = dg(x + \alpha_1 tw; tw).\)

By definition of $g$, this identity can be rewritten as a function of $df$:

\(C_{s,t} = df(x + \alpha_1 tw + sv; tw) - df(x + \alpha_1 tw; tw).\)

A second application of Taylor's theorem (Theorem 2.6) yields an $\alpha_2 \in ]0, 1[$ :

\(C_{s,t} = d^2 f(x + \alpha_1 tw + \alpha_2 sv; tw, sv) = st \, d^2 f(x + \alpha_1 tw + \alpha_2 sv; w, v)\)

using the positive homogeneity. In an analogous fashion, by interchanging the roles of $s$ and $t$, we get

\(\exists \alpha_3, \alpha_4 \in ]0, 1[, \quad C_{s,t} = st \, d^2 f(x + \alpha_3 tw + \alpha_4 sv; v; w).\)

Hence,

\(d^2 f(x + \alpha_1 tw + \alpha_2 sv; w, v) = d^2 f(x + \alpha_3 tw + \alpha_4 sv; v, w).\)

As $s \to 0$ and $t \to 0$, we get, by continuity of $d^2 f$, $d^2 f(x; w; v) = d^2 f(x; v; w).$

## 4 Convex and Semiconvex Functions

Recall Definitions 7.1 and 7.4 of Chapter 2 of a convex subset $U$ of $\mathbb{R}^n$ and of convex and strictly convex functions $f : \mathbb{R}^n \to \overline{\mathbb{R}}$ on a convex $U$.

### 4.1 Directionally Differentiable Convex Functions

**Theorem 4.1.** Let $U \subset \mathbb{R}^n$ be a convex open subset of $\mathbb{R}^n$ and $f : \mathbb{R}^n \to \overline{\mathbb{R}}$ be directionally differentiable$^{52}$ in $U$.

$^{52}$In the sense of Definition 3.1(iii), that is, for all $v \in \mathbb{R}^n$, the limit of the differential quotient

\(\lim_{t \to 0} \frac{f(x+tv) - f(x)}{t}\)

exists as $t$ goes to 0. This condition is equivalent to saying that for all $v \in \mathbb{R}^n$, $df(x; v)$ exists and $df(x; -v) = -df(x; v)$.

- (i) \( f \) is convex on \( U \) if and only if

\(\forall x, y \in U, \quad f(y) \ge f(x) + df(x; y-x). \quad (4.1)\)

- (ii) If, in addition, \( f \) is Gateaux differentiable in \( U \), then \( f \) is convex on \( U \) if and only if

\(\forall x, y \in U, \quad f(y) \ge f(x) + \nabla f(x) \cdot (y-x). \quad (4.2)\)

Proof. (i) (\(\Rightarrow\)) For all \(\lambda \in ]0, 1[\),

\( f(\lambda y + (1-\lambda)x) \le \lambda f(y) + (1-\lambda)f(x) \)
\(\Rightarrow f(x + \lambda(y-x)) - f(x) \le \lambda(f(y) - f(x))\).

By dividing by \(\lambda > 0\) and going to the limit as \(\lambda \to 0\), we get

\( df(x; y-x) \le f(y) - f(x) \).

(\(\Leftarrow\)) Conversely, apply condition (4.1) twice for \(\lambda \in ]0, 1[\) and \( x, y \in U \):

\( f(x) \ge f(x + \lambda(y-x)) + df(x + \lambda(y-x); -\lambda(y-x)) \)
\( f(y) \ge f(x + \lambda(y-x)) + df(x + \lambda(y-x); (1-\lambda)(y-x)) \).

Multiply the first inequality by \( 1-\lambda \) and the second by \( \lambda \). Add them up. As \( U \) is convex, \( x + \lambda(y-x) \in U \), and, by homogeneity, \( df(x + \lambda(y-x); -(y-x)) = -df(x + \lambda(y-x); y-x) \). This yields

\( (1-\lambda)f(x) + \lambda f(y) \ge f(x + \lambda(y-x)) \)

and the convexity of \( f \) on \( U \).

(ii) As \( f \) is Gateaux differentiable, its gradient exists and \( df(x; v) = \nabla f(x) \cdot v \). Substitute it in the expression of part (i).

**Theorem 4.2.** Let \( U \subset \mathbb{R}^n \) be a convex open subset of \( \mathbb{R}^n \) and \( f : \mathbb{R}^n \to \mathbb{R} \) be directionally differentiable on \( U \).

- (i) \( f \) is strictly convex on \( U \) if and only if

\(\forall x, y \in U, \quad x \neq y, \quad f(y) > f(x) + df(x; y-x). \quad (4.3)\)

- (ii) If, in addition, \( f \) is Gateaux differentiable in \( U \), then \( f \) is strictly convex on \( U \) if and only if

\(\forall x, y \in U, \quad x \neq y, \quad f(y) > f(x) + \nabla f(x) \cdot (y-x). \quad (4.4)\)

Proof. (i) If \( f \) is strictly convex on \( U \), we get (4.1) from Theorem 4.1. Therefore, for all x and y in U such that \( x \neq y \) and \( t \in ]0, 1[\),

\( df(x; t(y-x)) \le f(x + t(y-x)) - f(x). \)

By positive homogeneity, $tdf(x; y-x) = df(x; t(y-x))$. As $f$ is strictly convex, $f(x + t(y-x)) - f(x) = f((1-t)x + ty) - f(x) < (1-t)f(x) + tf(y) - f(x) = t[f(y) - f(x)] \Rightarrow tdf(x; (y-x)) < t[f(y) - f(x)]$.

By dividing both sides by $t$, we get (4.3). The proof of the converse is the same as the one of Theorem 4.1 but with $\lambda \in ]0, 1[$ and $x \neq y$.

(ii) Since $f$ is Gateaux differentiable, its gradient exists and $df(x; v) = \nabla f(x) \cdot v$. Substitute in part (i).

For the next theorem, recall Definition 5.3 of Chapter 2.

**Definition 4.1.** A symmetrical matrix $A$ is *positive definite* (resp., *positive semidefinite*) if $\forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0$ (resp., $\forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0$).

The property will be denoted $A > 0$ (resp., $A \ge 0$).

**Theorem 4.3.** Let $U \subset \mathbb{R}^n$ be open convex and $f : \mathbb{R}^n \to \mathbb{R}$ be of class $C^{(2)}$ on $U$.

- (i) $f$ is convex on $U$ if and only if $Hf(y) \ge 0$ for all $y \in U$.
- (ii) If there exists $x \in U$ such that $Hf(x) > 0$, then there exists a convex neighborhood $V(x)$ of $x$ such that $f$ is strictly convex on $V(x)$.

**Remark 4.1.** The converse of part (ii) of Theorem 4.3 is not true. Indeed, consider the function $f(x) = x^4$ defined on $\mathbb{R}$. Its second-order derivative is given by $f^{(2)}(x) = 12x^2$. At $x = 0$, $f$ is zero even if $f$ is strictly convex on any neighborhood of $x = 0$.

Proof of Theorem 4.3. We again make use of Taylor's Theorem (Theorem 2.6) applied to the function $g(t) = f(x + t(y-x))$. For all $x, y$ on $U$, there exists $\alpha \in ]0, 1[$ such that $f(y) = f(x) + \nabla f(x) \cdot (y-x) + \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)$.

- (i) If $f$ is convex on $U$, by Theorem 4.1, $0 \le f(y) - f(x) - \nabla f(x) \cdot (y-x) = \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)$.

But, since $U$ is open, there exists $r > 0$ such that $B_r(x) \subset U$. Therefore, $Hf(x + rb)b \cdot b \ge 0, \forall b \in B_1(0)$.

Since $f$ is of class $C^{(2)}$ and $\|rb\| < r$, as $r$ goes to 0, $Hf(x)b \cdot b \ge 0, \forall b \in B_1(0) \Rightarrow \forall v \in \mathbb{R}^n, Hf(x)v \cdot v \ge 0$ and \( Hf(x) \ge 0 \) for all \( x \in U \). Conversely, for all \( x, y \in U \), there exists \( \alpha \in ]0, 1[ \) such that
\( f(y) - f(x) - \nabla f(x) \cdot (y - x) = \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x) \ge 0 \)
since \( x + \alpha(y - x) \in U \) and, by assumption, \( Hf(x + \alpha(y - x)) \ge 0 \). The function \( f \) is then convex by Theorem 4.1.

- (ii) If \( Hf(x) > 0 \) for some \( x \in U \), then by continuity, there exists \( r > 0 \) such that
\( \overline{B_r(x)} \subset U \) and \( \forall y \in B_r(x), Hf(y) > 0 \).
Now make use of Taylor's theorem (Theorem 2.6) in \( B_r(x) \). Then, for all \( y, z \in B_r(x) \), \( y \neq z \), there exists \( \alpha \in ]0, 1[ \) such that
\( f(y) - f(z) - \nabla f(z) \cdot (y - z) = \frac{1}{2} Hf(z + \alpha(y - z))(y - z) \cdot (y - z) > 0 \)
since \( z + \alpha(y - z) \in B_r(x) \) and, by assumption, \( Hf(z + \alpha(y - z)) > 0 \). Therefore, for all \( y, z \in B_r(x) \), \( y \neq z \),
\( f(y) - f(z) - \nabla f(z) \cdot (y - z) > 0 \)
and, by Theorem 4.2, \( f \) is strictly convex on \( B_r(x) \).

## 4.2 Semidifferentiability and Continuity of Convex Functions

One of the most studied family of functions is the one of convex functions. In general, a convex function on a compact convex set \( U \) is not continuous and does not necessarily have a semidifferential in all points of \( U \) as illustrated by the graphs of Figure 3.9 corresponding to the two functions of Example 4.1.

![](img/5414775b3c1dab235750c9da1042cf00_135_0.png)

Figure 3.9. The two convex functions \( g_1 \) and \( g_2 \) on \( [0, 1] \) of Example 4.1.

### Example 4.1.

Consider the following convex discontinuous function \( g_1 : [0, 2] \to \mathbb{R} \):

\( g_1(x) \stackrel{\text{def}}{=} \begin{cases} 3/2, & \text{if } x = 0 \\ 1 - 1/x, & \text{if } 0 < x < 2 \\ 1, & \text{if } x = 2. \end{cases} \)

It is readily checked that \( dg_1(0; 1) = -\infty \) and \( dg_1(2; -1) = -\infty \).
