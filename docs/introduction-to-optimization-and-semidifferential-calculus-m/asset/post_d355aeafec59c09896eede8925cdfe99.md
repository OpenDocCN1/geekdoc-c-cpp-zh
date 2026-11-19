

- (ii) For the pair $(x, \xi), \lambda \in ]0, 1[$, and the pair $(y, \eta)$,

$(f \square g)(\lambda x + (1 - \lambda)\xi) \le f(\lambda x + (1 - \lambda)\xi - (\lambda y + (1 - \lambda)\eta)) + g(\lambda y + (1 - \lambda)\eta) \le f(\lambda(x-y) + (1-\lambda)(\xi-\eta)) + g(\lambda y + (1-\lambda)\eta) \le \lambda f(x - y) + (1 - \lambda)f(\xi - \eta) + \lambda g(y) + (1 - \lambda)g(\eta) \le \lambda [f(x - y) + g(y)] + (1 - \lambda)[f(\xi - \eta) + g(\eta)] \le \lambda \inf_y [f(x - y) + g(y)] + (1 - \lambda) \inf_\eta [f(\xi - \eta) + g(\eta)] = \lambda (f \square g)(x) + (1 - \lambda)(f \square g)(\xi)$.

- (iii) Compute

$\inf_{y \in \mathbb{R}^n} (\|x - y\| - I_U(y)) = \inf_{y \in U} \|x - y\| = d_U(x)$,

where $d_U(x)$ is the distance function from $x$ to $U$. Now

$I_U^*(x^*) = \sup_{x \in U} x^* \cdot x$

and for the norm $n(x) = \|x\|$.

$n^*(x^*) = \sup_x x^* \cdot x - \|x\| \le (\|x^*\| - 1) \|x\| \Rightarrow n^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \\ +\infty, & \text{if } \|x^*\| > 1 \end{cases} = I_{\overline{B_1(0)}}(x^*) \Rightarrow (n \square I_U)^*(x^*) = \sup_{x \in U} x^* \cdot x + I_{\overline{B_1(0)}}(x^*)$.

### Exercise 10.13

- (i) Let $B : \mathbb{R}^n \to \mathbb{R}^m$ be a linear map and $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, and define the _marginal value function_

$(Bf)(y) \stackrel{\text{def}}{=} \begin{cases} \inf_{x \in \mathbb{R}^n} \{ f(x) : Bx = y \}, & \text{if } y \in \text{Im } B \\ +\infty, & \text{if } y \notin \text{Im } B. \end{cases}$ (1.3)

Show that $(Bf)^* = f^* \circ B^\top$ and that, if $f$ is convex, then $Bf$ and $(Bf)^*$ are convex.

- (ii) Let $A : \mathbb{R}^m \to \mathbb{R}^n$ be a linear map and $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$. Show that

$(g^{**} \circ A)^* = (A^\top g^*)^{**}$

and that, for $g$ convex, we get the formula

$(cl \ g \circ A)^* = cl (A^\top g^*)$

(see R. T. ROCKAFELLAR [1, p. 38, Thm. 16.1, p. 142]).

**Answer.** (i) By definition, \( Bf : \mathbb{R}^m \to \mathbb{R} \) and for \( y^* \in \mathbb{R}^m \),
\[
\begin{aligned}
(Bf)^*(y^*) &= \sup_{y \in \mathbb{R}^m} \begin{cases} y^* \cdot y - \inf_{x \in \mathbb{R}^n} \{f(x) : Bx = y\}, & \text{if } y \in \text{Im } B \\ y^* \cdot y - \infty, & \text{if } y \notin \text{Im } B \end{cases} \\
&= \sup_{y \in \text{Im } B} \left( y^* \cdot y - \inf_{x \in \mathbb{R}^n, Bx = y} f(x) \right) \\
&= \sup_{y \in \text{Im } B} \sup_{x \in \mathbb{R}^n, Bx = y} (y^* \cdot y - f(x)) = \sup_{x \in \mathbb{R}^n} \sup_{y \in \text{Im } B, y = Bx} (y^* \cdot Bx - f(x)) \\
&= \sup_{x \in \mathbb{R}^n} \left( B^\top y^* \cdot x - f(x) \right) = f^*(B^\top y^*) = (f^* \circ B^\top)(y^*).
\end{aligned}
\]

Assume that \( f \) is convex. Let \( y_1, y_2 \in \text{Im } B \) and \( x_1, x_2 \in \mathbb{R}^n \) such that \( Bx_1 = y_1 \) and \( Bx_2 = y_2 \). For all \( \lambda \in ]0, 1[\), \( B(\lambda x_1 + (1 - \lambda)x_2) = \lambda Bx_1 + (1 - \lambda)Bx_2 = \lambda y_1 + (1 - \lambda)y_2 \) and
\[
\begin{aligned}
(Bf)(\lambda y_1 + (1 - \lambda)y_2) \le f(\lambda x_1 + (1 - \lambda)x_2) \le \lambda f(x_1) + (1 - \lambda)f(x_2) \\
(Bf)(\lambda y_1 + (1 - \lambda)y_2) \le \inf_{x \in \mathbb{R}^n, Bx_1=y_1} f(x) + (1 - \lambda) \inf_{x \in \mathbb{R}^n, Bx_2=y_2} f(x_2)
\end{aligned}
\]

and \( Bf \) is convex in the linear subspace \(\text{Im } B\). Since \( Bf \) is \( +\infty \) outside, \( Bf \) is convex on \( \mathbb{R}^m \).

(iii) For \( g : \mathbb{R}^n \to \mathbb{R} \) and \( A : \mathbb{R}^m \to \mathbb{R}^n \), \( g \circ A : \mathbb{R}^m \to \mathbb{R} \) and a quick computation yields
\[
(g \circ A)^*(y^*) = \sup_{y \in \mathbb{R}^n} \{y^* \cdot y - g(Ay)\},
\]
\[
(A^\top g^*)(y^*) = \begin{cases} \inf_{x \in \mathbb{R}^n} \{g^*(x) : A^\top x = y^*\}, & \text{if } y^* \in \text{Im } A^\top \\ +\infty, & \text{if } y^* \notin \text{Im } A^\top. \end{cases}
\]

In general, \( (g \circ A)^* \neq A^\top g^* \). By substituting \( f = g^* \) and \( B = A^\top \) in part (i), \( A^\top g^* \) is convex and
\[
\begin{aligned}
(g^{**} \circ A) = (g^*)^* \circ (A^\top)^\top &= (A^\top g^*)^* \\
\Rightarrow (g^{**} \circ A)^* &= \left[ (g^*)^* \circ (A^\top)^\top \right]^* = (A^\top g^*)^{**}.
\end{aligned}
\]

If \( g \) is convex, then \( g^{**} = cl \ g \) and \( (A^\top g^*)^{**} = cl (A^\top g^*) \) that yields the formula of R. T. ROCKAFELLAR [1, p. 38, Thm. 16.1, p. 142]:
\[
(cl \ g \circ A)^* = cl (A^\top g^*).
\]

## 2 Exercises of Chapter 3

### Exercise 7.1

Prove that the function (see Figure 3.10 of Chapter 3)

\( f(x, y) \stackrel{\text{def}}{=} \left\{ \begin{array}{ l l } \frac{xy^2}{x^2 + y^4}, & \text{if } x \neq 0 \\ 0, & \text{if } x = 0 \end{array} \right. \)

is directionally differentiable at \((x, y) = (0, 0)\), but is neither Gateaux differentiable nor continuous at \((x, y) = (0, 0)\). Note the following properties:

\( x < 0 \Rightarrow f(x, y) \le 0 \quad \text{and} \quad x > 0 \Rightarrow f(x, y) \ge 0 \quad f(-x, -y) = -f(x, y) \quad \text{and} \quad f(x, -y) = f(x, y) \)

**Answer.** By definition,

\( f(x_1, x_2) = \frac{x_1 x_2^2}{x_1^2 + x_2^4} \text{ if } x_1 \neq 0, \quad f(0, x_2) = 0 \)

and for all \( t \neq 0 \), the differential quotient is given by

\( g(t) = \frac{f(tv) - f(0)}{t} = \left\{ \begin{array}{ l l } 0, & \text{if } v_1 = 0 \\ \frac{tv_1(tv_2)^2 / t}{(tv_1)^2 + (tv_2)^4}, & \text{if } v_1 \neq 0. \end{array} \right. \)

Hence,

\( df(0; v) = 0 \text{ if } v_1 = 0. \)

If \( v_1 \neq 0 \),

\( g(t) = \frac{v_1 v_2^2}{v_1^2 + t^2 v_2^4} \rightarrow \frac{v_2^2}{v_1} \text{ as } t \rightarrow 0 \Rightarrow df(0; v) = \frac{v_2^2}{v_1}. \)

The function \( f \) is differentiable at \((0, 0)\) in all directions. However, it is not Gateaux differentiable at 0 since for \( v_1 \neq 0 \),

\( (v_1, v_2) \mapsto df(0, v) = v_2^2 / v_1 \)

is not linear.

To show that \( f \) is discontinuous at \((0, 0)\), it is sufficient to follow the curve \( x_1 = x_2^2 \), \( x_2 \neq 0 \), as \( x_2 \) goes to 0. In fact

\( f(x_2^2, x_2) = \frac{x_2^4}{x_2^4 + x_2^4} = \frac{1}{2} \neq 0 = f(0, 0). \)

### Exercise 7.2

Let $A : \mathbb{R}^n \to \mathbb{R}^n$ be linear (or an $n \times n$ matrix) and $b \in \mathbb{R}^n$. Define

$f(x) \stackrel{\text{def}}{=} \frac{1}{2} (Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n.$

- (i) Compute $df(x; v)$ (or $\nabla f(x)$) and $d^2 f(x; v; v)$ (or $Hf(x)$).

- (ii) Give necessary and sufficient conditions on $A, b$ for the convexity of $f$.

- (iii) Give necessary and sufficient conditions on $A, b$ for the strict convexity of $f$.

- (iv) Are the following functions $f$ associated with the matrices and vectors convex?

- (a) $A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ -1 \end{bmatrix}$, and (b) $A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$.

**Answer.** (i) Compute the directional derivative of $f$: for $t > 0$,

$q(t) = \frac{f(x+tv) - f(x)}{t}$

$= \left( \frac{1}{2} (A(x+tv) \cdot (x+tv) - (Ax) \cdot x) + [b \cdot (x+tv) - b \cdot x] \right) / t$

$= \frac{1}{2} (Ax \cdot x + Ax \cdot (tv) + A(tv) \cdot x + A(tv) \cdot (tv) - Ax \cdot x) / t + b \cdot v$

$= \frac{1}{2} (Ax \cdot v + Av \cdot x + t Av \cdot v) + b \cdot v$

and as $t$ goes to 0,

$df(x; v) = \frac{1}{2} (Ax \cdot v + Av \cdot x) + b \cdot v.$

It is readily seen that the map

$v \mapsto df(x; v)$

is linear and, if $A^\top$ denotes the transpose matrix of $A$,

$A = (a_{ij}), \quad A^\top = (a_{ji}),$

then

$df(x; v) = \left( \frac{1}{2} (A + A^\top) x + b \right) \cdot v.$

Therefore, the gradient is

$\nabla f(x) = \frac{1}{2} [A + A^\top] x + b.$

For the second-order semidifferential, consider the differential quotient

$p(t) \stackrel{\text{def}}{=} \frac{df(x+tw; v) - df(x; v)}{t}$ (2.1)

$= \frac{1}{t} \left\{ \left( \frac{1}{2} [A + A^\top] (x+tw) + b \right) \cdot v - \left( \frac{1}{2} [A + A^\top] x + b \right) \cdot v \right\}$ (2.2)

$= \left( \frac{1}{2} (A + A^\top) w \right) \cdot v$ (2.3)

