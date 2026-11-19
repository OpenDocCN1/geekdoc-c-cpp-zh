
with respect to the set

$U = \{x = (x_1, x_2) \in \mathbb{R}^2 : g(x) = x_1^2 = 0\}$

by using the Lagrange multipliers theorem. If this is not possible or if it provides no information, use the method of your choice.

## Exercise 5.2.

Find the maximum and the minimum of the function

$f(x, y, z) = -4xy - z^2$

with respect to the set

$U = \{(x, y, z) : x^2 + y^2 + z^2 = 1\}$

if they exist.

## Exercise 5.3.

Consider the parabola $P$ and the line $L$:

$P \stackrel{\text{def}}{=} \{(x_1, y_1) : y_1 = 2x_1^2\}, \quad L \stackrel{\text{def}}{=} \{(x_2, y_2) : y_2 = -1 + x_2\}$.

- (i) First prove the existence of a solution to the problem of finding the shortest distance between $P$ and $L$.

- (ii) Find the points of $P$ and $L$ that achieve that distance and compute that distance.

## Exercise 5.4.

- (i) Find the local minima of the function

$f(x) = (x_1 - 3)^2 + (x_2 - 4)^2$

with respect to the constraint

$U_0 = \{(x_1, x_2) \in \mathbb{R}^2 : x_1^2 + x_2^2 \le 1\}$.

- (ii) Introduce the extra variable $x_3$ and transform the constraint $U_0$ into

$U_1 = \{(x_1, x_2, x_3) \in \mathbb{R}^3 : x_1^2 + x_2^2 + x_3^2 = 1\}$.

Find the local minima of the function

$f(x_1, x_2, x_3) = (x_1 - 3)^2 + (x_2 - 4)^2$

with respect to $U_1$.

- (iii) What can you conclude by comparing the results of (i) and (ii)?

## Exercise 5.5.

Find the local minima of the function

\( f(x) = 2x_1^2 + x_2^2 - 2x_1 + 4x_2, \quad x = (x_1, x_2) \in \mathbb{R}^2 \)

with respect to

\( U_0 = \mathbb{R}^2, \)
\( U_1 = \left\{ (x_1, x_2) \in \mathbb{R}^2 : g(x_1, x_2) = 1 - x_1^2 + x_2 \le 0 \right\}, \)
\( U_2 = \left\{ (x_1, x_2) \mid x_1 \ge 0, \ x_2 \ge 0 \right\}. \)

## Exercise 5.6.

Find the minimizers of the function

\( f(x) = |x|^5 - 5x \)

with respect to the set

\( U = \left\{ x \in \mathbb{R} : g(x) = x^2 - 8x + 15 \le 0 \right\}. \)

## Exercise 5.7.

Let \( A \) be a positive definite symmetric \( 2 \times 2 \) matrix, \( b \) a vector of \( \mathbb{R}^2 \) of norm 1, and \( c \in \mathbb{R} \) a scalar. Define the ellipse \( E \) and the line \( L \):

\( E \stackrel{\text{def}}{=} \left\{ x = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} : Ax \cdot x \le 1 \right\}, \quad L \stackrel{\text{def}}{=} \left\{ y = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} : b \cdot y = c \right\}. \quad (5.1) \)

![](img/5414775b3c1dab235750c9da1042cf00_299_0.png)

**Figure 5.7.** The ellipse \( E \) and the line \( L \) as a function of \( c \).

(i) Prove that there exist points $(x, y) \in E \times L$ that minimize the distance $\|x - y\|$ between $E$ and $L$.

(ii) Prove that, if $E \cap L = \emptyset$, the minimizing points are given by the expressions

$x = \frac{c}{|c|} \frac{1}{\sqrt{A^{-1}b \cdot b}} A^{-1}b \in E \quad \text{and} \quad y = x + \frac{c}{|c|} \left( |c| - \sqrt{A^{-1}b \cdot b} \right) b \in L,$

that $|c| > \sqrt{A^{-1}b \cdot b}$, and that the minimum distance is given by

$\|x - y\| = |c| - \sqrt{A^{-1}b \cdot b}.$

Figure 5.7 shows the ellipse and the line for the parameters

$A = \begin{bmatrix} 5 & 2 \\ 2 & 1 \end{bmatrix}, \quad b = \frac{1}{\sqrt{5}} \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \quad c = \frac{4}{\sqrt{5}}$

$A^{-1} = \begin{bmatrix} 1 & -2 \\ -2 & 5 \end{bmatrix}, \quad A^{-1}b \cdot b = \frac{1}{5}, \quad \sqrt{A^{-1}b \cdot b} = \frac{1}{\sqrt{5}}$

$\hat{x} = \begin{bmatrix} 0 \\ 1 \end{bmatrix}, \quad \hat{y} = \hat{x} + \frac{3}{5} \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \frac{2}{5} \begin{bmatrix} 3 \\ 4 \end{bmatrix}, \quad \|\hat{y} - \hat{x}\| = \frac{3}{5}\sqrt{5}$

and the two cases $c = \pm 1/\sqrt{5}$ when the line is tangent to the ellipse.

## Appendix A. Inverse and Implicit Function Theorems

### 1 Inverse Function Theorem

Given an arbitrary function \( g : \mathbb{R}^n \to \mathbb{R}^m \) and \( y \in \mathbb{R}^m \), consider the problem of finding \( x \in \mathbb{R}^n \) such that

\( g(x) = y, \) (1.1)

that is, the inverse image of \( g^{-1}\{y\} \) of \( y \). This amounts to *solving equation* (1.1). If we now consider equation (1.1) for all \( y \), it is possible that, for each \( y \), equation (1.1) has a unique solution \( x = x(y) \). In that case, starting with the solution of equation (1.1), we can define the function \( y \mapsto h(y) = x(y) \) of \( y \). This function is called the *implicit function* defined by equation (1.1). It is characterized by the property

\( g(h(y)) = y. \) (1.2)

Naturally, such good conditions seldom occur. It might happen that for some values of \( y \), there are no solution \( x \), and that, for other values of \( y \), there are several solutions \( x \), even an infinity. The special case of interest to us is the following: assuming that we have a solution of equation (1.1), that is, for \( y = y_0 \), there exists \( x = x_0 \) such that \( y_0 = g(x_0) \). Our objective is to find out if for points sufficiently close to \( y_0 \), equation (1.1) has a unique solution near \( x_0 \). Under those conditions we indeed define an implicit function \( x = h(y) \) from the equation at *least in a neighborhood* of \( (x_0, y_0) \). The geometrical interpretation is simple. The equation

\( g(x) - y = 0 \)

defines a manifold in \( \mathbb{R}^n \times \mathbb{R}^m \), and we want to express this curve in the usual resolved form by computing \( x \) as a function of \( y \), in a neighborhood of the point \( (x_0, y_0) \).

**Theorem 1.1 (Inverse function theorem).** Let \( g : \mathbb{R}^n \to \mathbb{R}^n \) be a function of class \( C^{(1)} \) on a neighborhood \( W \) of a regular point \( x_0 \) of \( g \) so that \( g(x_0) = y_0 \). Then

- (i) *there exist open subsets* \( U \) *and* \( V \) *of* \( \mathbb{R}^n \) *such that* \( x_0 \in U, y_0 \in V \) *and a function g bijective from* \( U \) *to* \( V \), *that is, g injective on* \( U \) *and* \( g(U) = V \).

6 Cf. for instance W. Rudin [1, Thm. 9.17, p. 193].

- (ii) If \( g^{-1} \) is the inverse function of \( g \) (it exists according to (i)) defined on \( V \) by \( g^{-1}(g(x)) = x, \quad x \in U, \quad (1.3) \)

then \( g^{-1} \) is of class \( C^{(1)} \) on \( V \) and \( Dg^{-1}(y) = [Dg(g^{-1}(y))]^{-1} \) or in the more compact form

\( Dg^{-1} = [Dg]^{-1} \circ g^{-1} \text{ on } V. \)

Proof. See, for instance, W. RUDIN [1, Thm. 9.17, p. 193].

Remark 1.1. It can also be shown that, under the assumptions of Theorem 1.1, \( g^{-1} \) is of class \( C^{(k)}, k \ge 2 \), if \( g \) is of class \( C^{(k)} \).

### 2 Implicit Function Theorem

There are several versions of the implicit function theorem (see, for instance, A. DONTCHEV and R. T. ROCKAFELLAR [1]). This section gives a version suited for our purposes directly from the inverse function theorem.

**Theorem 2.1 (Implicit function theorem).** Let \( g : \mathbb{R}^n \to \mathbb{R}^m \) be a function of class \( C^{(1)} \) in a neighborhood of a regular point \( x_0 \) (that is, \( Dg(x_0) \) is surjective). Then, for all \( h \in \mathbb{R}^n \), there exist \( t_0 > 0 \) and a function \( x : ]-t_0, t_0[ \to \mathbb{R}^n \) of class \( C^{(1)} \) such that

\(\begin{cases} x(0) = x_0 \\ x'(0) = h \end{cases} \text{ and } g(x(t)) = g(x_0) + t Dg(x_0)h, \quad -t_0 < t < t_0. \quad (2.1)\)

Proof. Given \( \alpha \in \mathbb{R}^m \) and \( t \in \mathbb{R} \), define the function \( \gamma : \mathbb{R} \times \mathbb{R}^m \to \mathbb{R}^m \) as

\(\gamma(t, \alpha) \stackrel{\text{def}}{=} g \left( x_0 + \sum_{j=1}^m \alpha_j \nabla g_j(x_0) + th \right) - g(x_0) - t Dg(x_0)h. \quad (2.2)\)

Recall that

\( Dg(x_0)^\top \alpha = \sum_{j=1}^m \alpha_j \nabla g_j(x_0). \quad (2.3) \)

By construction, \( \gamma(0, 0) = 0 \) and

\( D_\alpha \gamma(t, \alpha) = Dg(x_0 + Dg(x_0)^\top \alpha + th) Dg(x_0)^\top, \quad D_t \gamma(0, 0) = Dg(x_0) Dg(x_0)^\top. \)

Finally, the matrix \( g'(x_0)g'(x_0)^\top \) associated with \( Dg(x_0)Dg(x_0)^\top \) is positive definite (and hence invertible and of maximal rank \( m \)),

\( g'(x_0)g'(x_0)^\top > 0, \)

since \( Dg(x_0) \) is surjective and hence \( Dg(x_0)^\top \) is injective. It can also be checked that \( (t, \alpha) \mapsto \gamma(t, \alpha) \) is of class \( C^{(1)} \).
