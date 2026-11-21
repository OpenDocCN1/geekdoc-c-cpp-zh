

At \(x^*\), the basis remains the same, but we now have \(r_1 = 0\) (with \(x_1 > 0\)) and \(r_5 > 0\) (with \(x_5 = 0\)), and so the solution \(x^*\) is a KKT point (and an optimum in this case).

![](img/2ce420a32f8b3962c0be959feb5a63d9_133_0.png)

b. The reduced gradient method would essentially imitate the steepest descent method in the initial iterations for this example by following the negative (reduced) gradient as illustrated in the figure below, until the trajectory intersects the constraint \(x_5 = 0\) as shown in the figure at the depicted point \(x^4\). At this solution, we now have the following:

- Nonbasic variables: \(\{x_1, x_5\}\);
- Basic variables: \(\{x_2, x_3, x_4\}\);
- \(r_1 > 0\) and \(r_5 > 0\).

Since \(x_5 = 0\), the method would decrease \(x_1\) (holding \(x_5 = 0\)), and thus reach the solution \(x^*\) and verify this to be optimal as in Part (a) above.

![](img/2ce420a32f8b3962c0be959feb5a63d9_134_0.png)

c. In this case, using the quadratic programming subproblem (10.62) in the space of the superbasic variables at the starting solution \( x^1 \), where we have \( \{x_1, x_2\} \) as superbasic variables and \( \{x_3, x_4, x_5\} \) as basic variables, the direction generated is essentially oriented toward the unconstrained optimum (of the given *quadratic* objective function). Performing a line search along this direction produces the new iterate \( x^2 \) as shown in the figure.

Now, at \( x^2 \), since the basic variable \( x_5 \) has become zero, we exchange it in the basis with \( x_2 \), say, so that we now have:

- Nonbasic variables: \( \{x_5\} \);
- Superbasic variables: \( \{x_1\} \);
- Basic variables: \( \{x_2, x_3, x_4\} \);
- \( r_1 < 0 \).

The quadratic approximation in the superbasic variable space over the one-dimensional subspace defined by \( x_5 = 0 \) essentially generates the same direction as would be obtained by the convex simplex or the reduced gradient method in this case, and leads to the solution \( x^* \) in the next iterations, which is then verified to be a KKT point (optimal in this case) as in Parts (a) and (b) above.

![](img/2ce420a32f8b3962c0be959feb5a63d9_135_0.png)

## 10.44

We first add slack variables \( x_3 \) and \( x_4 \) to the first two inequalities.

Start with \( x^1 = [0 \ 0 \ 6 \ 6 \ 4]^t \). \( I_1 = \{3, 4\} \)

### Iteration 1:

| | nb \(x_1\) | nb \(x_2\) | b \(x_3\) | b \(x_4\) |
|---|---|---|---|---|
| Solution \(x^1\) | 0 | 0 | 6 | 4 |
| \(\nabla f(x^1)\) | 3 | -4 | 0 | 0 |
| | 3 | 2 | 1 | 0 |
| \(\nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | -1 | 2 | 0 | 1 |
| \(\mathbf{r}\) | 3 | -4 | 0 | 0 |

\( \alpha = 4, \beta = 0; \alpha > \beta; v = 2; d = [0 \ 1 \ -2 \ -2]^t \);

\(\hat{\lambda}_{\max} = \min\{6/2, 4/2\} = 2; \hat{\lambda}_1 = \min\{2, \sqrt{\frac{2}{3}}\} = \sqrt{\frac{2}{3}}\). Hence,
\(x^2 = \left[ 0, \frac{\sqrt{2}}{\sqrt{3}}, 6 - \frac{2\sqrt{2}}{\sqrt{3}}, 4 - \frac{2\sqrt{2}}{\sqrt{3}} \right]^T\).

### Iteration 2: \(I_2 = \{3, 4\}\).

| | nb \(x_1\) | nb \(x_2\) | b \(x_3\) | b \(x_4\) |
|---|---|---|---|---|
| Solution \(x^2\) | 0 | \(\sqrt{2}/\sqrt{3}\) | \(6 - \frac{2\sqrt{2}}{\sqrt{3}}\) | \(4 - \frac{2\sqrt{2}}{\sqrt{3}}\) |
| \(\nabla f(x^2)\) | 3 | 0 | 0 | 0 |
| | 1 | 2 | 1 | 0 |
| \(\nabla_{B^-} f(x^2) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | -1 | 2 | 0 | 1 |
| r | 3 | 0 | 0 | 0 |

We know \(\alpha = 0\) and \(\beta = 0\), and so we stop. The solution \(\overline{x}_1 = 0, \overline{x}_2 = \sqrt{2}/\sqrt{3}\) is a KKT point. Note that the Hessian \(H(x) = \begin{bmatrix} 6x_1 - 2 & 0 \\ 0 & 12x_2 \end{bmatrix}\) is indefinite over the feasible region, and so is \(H(\overline{x})\). However, the KKT system for Problem P' to minimize \(f(x)\) over the relaxed nonnegative region \(x \ge 0\) is given by

- \(3x_1^2 - 2x_1 + 3 - u_1 = 0\) (1)
- \(6x_2^2 - 4 - u_2 = 0\) (2)
- \((x_1, x_2) \ge 0, (u_1, u_2) \ge 0, x_1 u_1 = x_2 u_2 = 0\). (3)

Multiplying (1) by \(x_1\) and (2) by \(x_2\) and using (3) yields

- \(3x_1^3 - 2x_1^2 + 3x_1 = 0\) (4)
- \(6x_2^3 - 4x_2 = 0\). (5)

Hence, (4) yields \(x_1 = 0\) as the only real root, which from (1) yields the Lagrange multiplier \(u_1 = 3\). Also, from (5), we get that either \(x_2 = 0\), which means that \( u_2 = -4 \) from (2), or \( x_2 = \sqrt{2}/\sqrt{5} \), which yields \( u_2 = 0 \). Hence, the *unique* KKT solution to Problem P' is \( \bar{x} = (0, \sqrt{2}/\sqrt{3}) \) with Lagrange multipliers (3, 0), and since the KKT conditions are *necessary* for Problem P' (because the constraints are linear), we get that \( \bar{x} \) uniquely solves Problem P'. But \( \bar{x} \) is also a feasible (KKT) solution to the given problem, which is a restriction of Problem P', and so \( \bar{x} \) is the unique global optimum for the given problem.

## 10.47

- a. By the given formula, we have that \( d = 0 \iff r_j \ge 0 \) for all \( j \in J \), with \( r_j = 0 \) if \( x_j > 0 \), where \( J \) is the index set of the nonbasic variables. By Theorem 10.6.1, this happens if and only if the given point \( x \) is a KKT point. (Note that this condition implies that \( \min\{r_N^T d_N : d_j \ge 0 \text{ if } x_j = 0 \text{ for } j \in J\} = 0 \).)
- b. By Part (a), if \( \bar{d} \neq 0 \) at some \( \bar{x} \), then \( \bar{d}_N \neq 0 \) and we have \( \nabla f(\bar{x})^T \bar{d} = r_N^T \bar{d}_N < 0 \) where \( d_N = \bar{d}_N \) solves the following problem:
  \[
  \min\{r_N^T d_N : d_j \ge 0 \text{ if } x_j = 0 \text{ for } j \in J\}. \quad (1)
  \]

Hence, \( \bar{d} \) is an improving direction. Furthermore, since \( \bar{x}_B > 0 \) and since \( \bar{d}_j \ge 0 \) if \( \bar{x}_j = 0 \) for \( j \in J \), we have that \( \bar{d} \) is also a feasible direction (with \( \bar{d}_B = -B^{-1} N \bar{d}_N \)).

- c. Let \( f(x) = 3e^{-2x_1+x_2} + 2x_1^2 + 2x_1x_2 + 3x_2^2 + x_1 + 3x_2 \).

Denote \( x_3 \) and \( x_4 \) as the slack variables in the two structural inequality constraints, respectively, and let \( x^k \) and \( d^k \) be the iterates and the search direction, respectively, at iteration \( k \). Thus,

\[
\nabla f(x) = \begin{bmatrix} -6e^{-2x_1+x_2} + 4x_1 + 2x_2 + 1 \\ 3e^{-2x_1+x_2} + 2x_1 + 6x_2 + 3 \\ 0 \\ 0 \end{bmatrix}
\]

### Iteration 1.

$x^1 = (0, 0, 4, 3)^t$ with $f(x^1) = 3$.
$\nabla f(x^1) = (-5, 6, 0, 0)^t$.

Nonbasic variables: $(x_1, x_2) = (0, 0)$

Basic variables: $(x_3, x_4) = (4, 3)$.

| | nb \(x_1\) | nb \(x_2\) | b \(x_3\) | b \(x_4\) |
|---|---|---|---|---|
| Solution \(x^1\) | 0 | 0 | 4 | 3 |
| \(\nabla f(x^1)\) | -5 | 6 | 0 | 0 |
| \(\nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | 2 | 1 | 1 | 0 |
| | -1 | 1 | 0 | 1 |
| \(r\) | -5 | 6 | 0 | 0 |

Hence, \(d_N = \begin{bmatrix} 5 \\ 0 \end{bmatrix}\) and \(d_B = -\begin{bmatrix} 2 \\ -5 \\ -1 \end{bmatrix}\). Thus, \(d^1 = [5, 0, -10, 5]^t\).
with \(\lambda_{max} = 4/10 = 0.4\). The line search problem is given as follows:

minimize \(\{f(x^1 + \lambda d^1) : 0 \le \lambda \le \lambda_{max}\}\),

which yields \(\lambda^* = 0.08206\). This leads to the new iterate

\(x^2 = (0.4103, 0, 3.1794, 3.4103)^t\) with \(f(x^2) = 2.0675\).

Retaining the same basis, we get the following:

### Iteration 2.

| | nb \(x_1\) | nb \(x_2\) | b \(x_3\) | b \(x_4\) |
|---|---|---|---|---|
| Solution \(x^2\) | 0.4103 | 0 | 3.1794 | 3.4103 |
| \(\nabla f(x^2)\) | 0 | 2.5 | 0 | 0 |
| \(\nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | 2 | 1 | 1 | 0 |
| | -1 | 1 | 0 | 1 |
| \(r\) | 0 | 2.5 | 0 | 0 |

Since \( r_1 = 0 \) and \( r_2 > 0 \) with \( x_2 = 0 \), the current solution \( x^2 \) is a KKT point. Because \( f \) is strictly convex (the Hessian of \( f \) is PD in the \( (x_1, x_2) \)-space), we get that \( x^2 \) is the unique global minimum.

- d. Consider the following problem:
- Minimize \( -x_1 - x_2 \)
- subject to
- \( x_1 + x_3 = 1 \)
- \( x_2 + x_4 = 1 \)
- \( (x_1, x_2, x_3, x_4) \ge 0 \).

Let \( x^k = (0, 1 - \frac{1}{k}, 1, \frac{1}{k})' \) for \( k \ge 3 \), so that we have \( \{x_2, x_3\} \) as basic variables, and \( \{x_1, x_4\} \) as nonbasic variables. At iteration \( k \), we have the following:

| | nb \( x_1 \) | b \( x_2 \) | b \( x_3 \) | nb \( x_4 \) |
|---|---|---|---|---|
| Solution \( x^k \) | 0 | \( 1 - \frac{1}{k} \) | 1 | \( \frac{1}{k} \) |
| \( \nabla f(x^k) \) | -1 | -1 | 0 | 0 |
| \( \nabla_B f(x^k) = \begin{bmatrix} 0 \\ -1 \end{bmatrix} \) Basic: \( x_3 \ x_2 \) | 1 | 0 | 1 | 0 |
| | | 0 | 1 | 0 | 1 |
| \( \mathbf{r} \) | -1 | 0 | 0 | 1 |

Thus, \( d_N = -r_N = \begin{bmatrix} 1 \\ -1 \end{bmatrix}' \), and \( d_B = 1 \begin{bmatrix} -1 \\ 0 \end{bmatrix} - 1 \begin{bmatrix} 0 \\ -1 \end{bmatrix} \), i.e.,

\( d_B = \begin{bmatrix} 1 \\ -1 \end{bmatrix} \)

Hence, \( d^k = [1, 1, -1, -1]' \).

As \( k \to \infty \), we get \( x^k \to \bar{x} \equiv [0, 1, 1, 0]' \) and

