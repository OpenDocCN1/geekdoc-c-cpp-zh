
## 2.50

Consider the pair of primal and dual LPs below, where $e$ is a vector of ones in $\mathbb{R}^P$ :

P: Max $e^T u$
subject to $A^T u + B^T v = 0$
$u \ge 0, v$ unres.

D: Min $0^T x$
subject to $Ax \ge e$
$Bx = 0$
$x$ unres.

Hence, System 2 has a solution $\Leftrightarrow \mathcal{P}$ is unbounded (take any solution to System 2 and multiply it with a scalar $\lambda$ and take $\lambda \rightarrow \infty$) $\Leftrightarrow \mathcal{D}$ is infeasible (since $\mathcal{P}$ is homogeneous) $\Leftrightarrow$ there does not exist a solution to $Ax > 0, Bx = 0 \Leftrightarrow$ System 1 has no solution.

## 2.51

Consider the following two systems for each $i \in \{1, ..., m\}$ :

**System I:** $Ax \ge 0$ with $A_i x > 0$

**System II:** $A^T y = 0, y \ge 0$, with $y_i > 0$,

where $A_i$ is the $i$th row of $A$. Accordingly, consider the following pair of primal and dual LPs:

P: Max $e_i^T y$
subject to $A^T y = 0$
$y \ge 0$

D: Min $0^T x$
subject to $Ax \ge e_i$
$x$ unres.

where $e_i$ is the $i$th unit vector. Then, we have that System II has a solution $\Leftrightarrow P$ is unbounded $\Leftrightarrow D$ is infeasible $\Leftrightarrow$ System I has no solution. Thus, exactly one of the systems has a solution for each $i \in \{1, ..., m\}$. Let $I_1 = \{i \in \{1, ..., m\} : \text{System I has a solution; say } x^i\}$, and let $I_2 = \{i \in \{1, ..., m\} : \text{System II has a solution; say } y^i\}$. Note that $I_1 \cup I_2 = \{1, ..., m\}$ with $I_1 \cap I_2 = \varnothing$. Accordingly, let $\overline{x} = \sum_{i \in I_1} x^i$ and $\overline{y} = \sum_{i \in I_2} y^i$, where $\overline{x} = 0$ if $I_1 = \varnothing$ and $\overline{y} = 0$ if $I_2 = \varnothing$. Then it is easily verified that $\overline{x}$ and $\overline{y}$ satisfy Systems 1 and 2, respectively, with $A\overline{x} + \overline{y} = \sum_{i \in I_1} Ax^i + \sum_{i \in I_2} y^i > 0$ since $Ax^i \ge 0, \forall i \in I_1$, and $y^i > 0, \forall i \in I_2$, and moreover, for each row $i$ of this system, if $i \in I_1$ then we have $A_i x^i > 0$ and if $i \in I_2$ then we have $y^i > 0$.

## 2.52

Let $f(x) = e^{-\bar{x}_1} - \bar{x}_2$. Then $S_1 = \{x : f(x) \le 0\}$. Moreover, the Hessian of $f$ is given by $\begin{bmatrix} e^{-\bar{x}_1} & 0 \\ 0 & 0 \end{bmatrix}$, which is positive semidefinite, and so, $f$ is a convex function. Thus, $S$ is a convex set since it is a lower-level set of a convex function. Similarly, it is readily verified that $S_2$ is a convex set.

Furthermore, if $\bar{x} \in S_1 \cap S_2$, then we have $-e^{-\bar{x}_1} \ge \bar{x}_2 \ge e^{-\bar{x}_1}$ or $2e^{-\bar{x}_1} \le 0$, which is achieved only in the limit as $\bar{x} \to \infty$. Thus, $S_1 \cap S_2 = \emptyset$. A separating hyperplane is given by $x_2 = 0$, with $S_1 \subseteq \{x : x_2 \ge 0\}$ and $S_2 \subseteq \{x : x_2 \le 0\}$, but there does not exist any strongly separating hyperplane (since from above, both $S_1$ and $S_2$ contain points having $x_2 \to 0$).

## 2.53

Let $f(x) = x_1^2 + x_2^2 - 4$. Let $X = \{\bar{x} : \bar{x}_1^2 + \bar{x}_2^2 = 4\}$. Then, for any $\bar{x} \in X$, the first-order approximation to $f(x)$ is given by

$f_{FO}(x) = f(\bar{x}) + (x - \bar{x})^T \nabla f(\bar{x}) = (x - \bar{x})^T \begin{bmatrix} 2\bar{x}_1 \\ 2\bar{x}_2 \end{bmatrix} = (2\bar{x}_1)x_1 + (2\bar{x}_2)x_2 - 8$.

Thus $S$ is described by the intersection of infinite halfspaces as follows:

$(2\bar{x}_1)x_1 + (2\bar{x}_2)x_2 \le 8, \forall \bar{x} \in X$,

which represents replacing the constraint defining $S$ by its first-order approximation at all boundary points.

## 2.57

For the existence and uniqueness proof see, for example, *Linear Algebra and Its Applications* by Gilbert Strang (Harcourt Brace Jovanovich, Inc., 1988).

If $L = \{(x_1, x_2, x_3) : 2x_1 + x_2 - x_3 = 0\}$, then $L$ is the nullspace of $A = [2 \ 1 \ -1]$, and its orthogonal complement is given by $\lambda \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix}$ for any $\lambda \in \mathbb{R}$. Therefore, $\mathbf{x}_1$ and $\mathbf{x}_2$ are orthogonal projections of $\mathbf{x}$ onto $L$, and $L^\perp$, respectively. If $\mathbf{x} = (1 \ 2 \ 3)$, then $\begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} = \mathbf{x}_1 + \mathbf{x}_2$ where $\mathbf{x}_2 = \lambda \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix}$.

Thus, $\begin{bmatrix} 1 & 2 & 3 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix} = \lambda \begin{bmatrix} 2 & 1 & -1 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix} \Rightarrow \lambda = \frac{1}{6}$. Hence, $\mathbf{x}_1 = \frac{1}{6}(4 \ 11 \ 19)$ and $\mathbf{x}_2 = \frac{1}{6}(2 \ 1 \ -1)$.

- 3.1
  - a. [ -4 -4; -4 0 ] is indefinite. Therefore, f(x) is neither convex nor concave.
  - b. H(x) = e^{-(x_1 + 3x_2)} [ x_1 - 2, 3(x_1 - 1); 3(x_1 - 1), 9x_1 ]. Definiteness of the matrix H(x) depends on x_1. Therefore, f(x) is neither convex nor concave (over R^2).
  - c. H = [ -2 4; -4 -6 ] is indefinite since the determinant is negative. Therefore, f(x) is neither convex nor concave.
  - d. H = [ 4 2 -5; 2 2 0; -5 0 4 ] is indefinite. Therefore, f(x) is neither convex nor concave.
  - e. H = [ -4 8 3; 8 -6 4; 3 4 -4 ] is indefinite. Therefore, f(x) is neither convex nor concave.

## 3.2

$f^*(x) = abx^b - e^2 - ax^b [abx^b - (b - 1)]$. Hence, if $b = 1$, then $f$ is convex over $\{x : x > 0\}$. If $b > 1$, then $f$ is convex whenever $abx^b \ge (b - 1)$, i.e., $x \ge [(b - 1) / ab]^{(1/b)}$.

## 3.3

$f(x) = 10 - 3(x_2 - x_1^2)^2$, and its Hessian matrix is $H(x) = 6 \begin{bmatrix} -6x_1^2 + 2x_2 & 2x_1 \\ 2x_1 & -1 \end{bmatrix}$. Thus, $f$ is not convex anywhere and for $f$ to be concave, we need $-6x_1^2 + 2x_2 \le 0$ and $6x_1^2 - 2x_2 - 4x_1^2 \ge 0$, i.e., $3x_1^2 \ge x_2$ and $x_1^2 \ge x_2$, i.e., $x_1^2 \ge x_2$. Hence, if $S = \{(x_1, x_2) : -1 \le x_1 \le 1, -1 \le x_2 \le 1\}$, then $f(x)$ is neither convex nor concave on $S$.

If $S$ is a convex set such that $S \subseteq \{(x_1, x_2) : x_1^2 \ge x_2\}$, then $H(x)$ is negative semidefinite for all $x \in S$. Therefore, $f(x)$ is concave on $S$.

## 3.4

$f(x) = x^2(x^2 - 1)$, $f'(x) = 4x^3 - 2x$, and $f''(x) = 12x^2 - 2 \ge 0$ if $x^2 \ge 1/6$. Thus $f$ is convex over $S_1 = \{x : x \ge 1/\sqrt{6}\}$ and over $S_2 = \{x : x \le -1/\sqrt{6}\}$. Moreover, since $f''(x) > 0$ whenever $x > 1/\sqrt{6}$ or $x < -1/\sqrt{6}$, and thus $f$ lies strictly above the tangent plane for all $x \in S_1$ as well as for all $x \in S_2$, $f$ is strictly convex over $S_1$ and over $S_2$. For all the remaining values for $x$, $f(x)$ is strictly concave.

## 3.9

Consider any $x_1, x_2 \in R^n$, and let $x_\lambda = \lambda x_1 + (1-\lambda)x_2$ for any $0 \le \lambda \le 1$. Then
$f(x_\lambda) = \max \{f_r(x_\lambda), ..., f_k(x_\lambda)\} = f_r(x_\lambda)$ for some $r \in \{1, ..., k\}$, whence $f(x_\lambda) \le \lambda f_r(x_1) + (1-\lambda) f_r(x_2)$ by the convexity of $f_r$, i.e., $f(x_\lambda) \le \lambda f(x_1) + (1-\lambda)f(x_2)$ since $f(x_1) \ge f_r(x_1)$ and $f(x_2) \ge f_r(x_2)$. Thus $f$ is convex.

If $f_1, ..., f_k$ are concave functions, then $-f_1, ..., -f_k$ are convex functions $\Rightarrow \max\{-f_1(x), ..., -f_k(x)\}$ is convex i.e., $-\min\{f_1(x), ..., f_k(x)\}$ is convex, i.e., $f(x) \equiv \min\{f_1(x), ..., f_k(x)\}$ is concave.

## 3.10

Let $x_1, x_2 \in R^n$, $\lambda \in [0, 1]$, and let $x_\lambda = \lambda x_1 + (1-\lambda)x_2$. To establish the convexity of $f()$ we need to show that $f(x_\lambda) \le \lambda f(x_1) + (1-\lambda)f(x_2)$.
Notice that
$f(x_\lambda) = g[h(x_\lambda)] \le g[\lambda h(x_1) + (1-\lambda)h(x_2)]$
$\le \lambda g[h(x_1)] + (1-\lambda)g[h(x_2)]$
$= \lambda f(x_1) + (1-\lambda)f(x_2)$.
In this derivation, the first inequality follows since $h$ is convex and $g$ is nondecreasing, and the second inequality follows from the convexity of $g$. This completes the proof.

## 3.11

Let $x_1, x_2 \in S$, $\lambda \in [0, 1]$, and let $x_\lambda = \lambda x_1 + (1-\lambda)x_2$. To establish the convexity of $f$ over $S$ we need to show that $f(x_\lambda) - \lambda f(x_1) - (1-\lambda)f(x_2) \le 0$. For notational convenience, let
