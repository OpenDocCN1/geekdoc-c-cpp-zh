
\(\le \min \{ c' x : x \in S_1, y \in S_2, x = y \} = v_1\), where the inequality follows since \(S_2 \subseteq \{ y : Ay = b\}\). This proves the stated result, where (1) and (2) provide the required partial convex hull relationships.

### 6.9 First, we show that if \((d'_u, d'_v) = (0, 0)\), then \((\bar{u}, \bar{v})\) solves Problem (D). Problem (D) seeks the maximum of a concave function \(\theta(u, v)\) over \(\{(u, v) : u \ge 0\}\), and so the KKT conditions are sufficient for optimality. To show that \((\bar{u}, \bar{v})\) is a KKT point for (D), we need to demonstrate that there exists a vector \(z_1\) such that

```
\(-\nabla_u \theta(\bar{u}, \bar{v}) - z_1 = 0\)
\(-\nabla_v \theta(\bar{u}, \bar{v}) = 0\)
\(z_1^T \bar{u} = 0, z_1 \ge 0.\)
```

By assumption, we have \(\nabla_u \theta(\bar{u}, \bar{v}) = h(\bar{x}) = 0\), and \(\nabla_v \theta(\bar{u}, \bar{v}) = g(\bar{x})\). Moreover, since \(d'_u = 0\), we necessarily have \(g(\bar{x}) \le 0\) and \(g(\bar{x})^T \bar{u} = 0\). Thus, \(z_1 = -g(\bar{x})\) solves the KKT system, which implies that \((\bar{u}, \bar{v})\) solves (D). (Alternatively, note from above that if \(\bar{x}\) evaluates \(\theta(\bar{u}, \bar{v})\), then the given condition implies that \(\bar{x}\) is feasible to P with \(\bar{u}^T g(\bar{x}) = 0\), and hence \((\bar{x}, \bar{u}, \bar{v})\) is a saddle point, and so by Theorem 6.2.5, \(\bar{x}\) and \((\bar{u}, \bar{v})\) respectively solve P and D with no duality gap.)

Next, we need to show that if \((d'_u, d'_v) \neq (0, 0)\), then \((d'_u, d'_v)\) is a feasible ascent direction of \(\theta(u, v)\) at \((\bar{u}, \bar{v})\). Notice that \(v\) is a vector of unrestricted variables, and by construction \(d'_u \ge 0\) whenever \(\bar{u}_i = 0\). Hence, \((d'_u, d'_v)\) is a feasible direction at \((\bar{u}, \bar{v})\). To show that it is also an ascent direction, let us consider \(\nabla \theta(\bar{u}, \bar{v})^t d\) :

```
\(\nabla \theta(\bar{u}, \bar{v})^t d = \nabla_u \theta(\bar{u}, \bar{v})^t d'_u + \nabla_v \theta(\bar{u}, \bar{v})^t d'_v = g(\bar{x})^t \hat{g}(\bar{x}) + h(\bar{x})^t h(\bar{x})\)
\(= h(\bar{x})^t h(\bar{x}) + \sum_{i: \bar{g}_i > 0} g_i^2(\bar{x}) + \sum_{i: \bar{g}_i = 0} g_i(\bar{x}) \max\{0, g_i(\bar{x})\}.\)
```

All the foregoing terms are nonnegative and at least one of these is positive, for otherwise, we would have \((d'_u, d'_v) = (0, 0)\).

Thus, \(\nabla \theta(\bar{u}, \bar{v})' d > 0\). This demonstrates that \((d'_u, d'_v)\) is an ascent direction of \(\theta(u, v)\) at \((\bar{u}, \bar{v})\).

In the given numerical example,

```
\(\theta(u_1, u_2) = \min \{ x_1^2 + x_2^2 + u_1(-x_1 - x_2 + 4) + u_2(x_1 + 2x_2 - 8) : (x_1, x_2) \in R^2 \}\)
```

### Iteration 1: \((u_1, u_2) = (0, 0)\)

At \((u_1, u_2) = (0, 0)\) we have \(\theta(0, 0) = 0\), with \(\bar{x}_1 = \bar{x}_2 = 0\). Thus, \(d_1 = \max \{0, 4\} = 4\), and \(d_2 = \max \{0, -8\} = 0\). Next, we need to maximize the function \(\theta(u_1, u_2)\) from \((0, 0)\) along the direction \((4, 0)\). Notice that

```
\(\theta[(0, 0) + \lambda(4, 0)] = \theta(4\lambda, 0)\)
\(= \min \{ x_1^2 + x_2^2 + 4\lambda(-x_1 - x_2 + 4) : (x_1, x_2) \in R^2 \}\)
\(= \min \{ x_1^2 - 4\lambda x_1 : x_1 \in R \}\)
\(+ \min \{ x_2^2 - 4\lambda x_2 : x_2 \in R \} + 16\lambda\)
\(= -8\lambda^2 + 16\lambda,\)
```

and \(\max \{ \theta(4\lambda, 0) : \lambda \ge 0 \}\) is achieved at \(\lambda^* = 1\). Hence, the new iterate is \((4, 0)\).

### Iteration 2: \((u_1, u_2) = (4, 0)\)

At \((u_1, u_2) = (4, 0)\) we readily obtain that

```
\(\theta(4, 0) = \min \{ x_1^2 + x_2^2 + 4(-x_1 - x_2 + 4) : (x_1, x_2) \in R^2 \} = 8,\)
```

with \(\bar{x}_1 = \bar{x}_2 = 2\). Thus, \(d_1 = g_1(2, 2) = 0\), and \(d_2 = \max \{0, -2\} = 0\). Based on the property of the dual problem, we conclude that at \((u_1, u_2) = (4, 0)\) the Lagrangian dual function \(\theta(u_1, u_2)\) attains its maximum value. Thus \((\bar{u}_1, \bar{u}_2) = (4, 0)\) is an optimal solution to Problem D.

### 6.14 Let \(\theta_1(v_0, v)\) be the Lagrangian dual function for the transformed problem.

That is, \(\theta_1(v_0, v) = \inf\{f(x) + v_0^T(g(x) + s) + v^T h(x) : (x, s) \in X'\}\).

The above formulation is separable in the variables \(x\) and \(s\), which yields \(\theta_1(v_0, v) = \inf\{f(x) + v_0^T g(x) + v^T h(x) : x \in X\} + \inf\{v_0^T s : s \ge 0\}\).

Note that if \(v_0 \ge 0\), then \(\inf\{v_0^T s : s \ge 0\} = 0\), and otherwise, we get \(\inf\{v_0^T s : s \ge 0\} = -\infty\). Therefore, the dual problem seeks the unconstrained maximum of \(\theta_1(v_0, v)\), where

\(\theta_1(v_0, v) = \begin{cases} \inf\{f(x) + v_0^T g(x) + v^T h(x) : x \in X\} & \text{if } v_0 \ge 0 \\ -\infty & \text{otherwise.} \end{cases}\)

This representation of \(\theta_1(v_0, v)\) shows that the two dual problems are equivalent (with \(v_0 = u\)).

### 6.15 For simplicity, we switch to the minimization of \(f(x) = -3x_1 - 2x_2 - x_3\).

- a. \(\theta(u) = -4u_1 - 3u_2 + \min\{(-3+u_1)x_1 + (-2+2u_1)x_2 + (-1+u_2)x_3 : x \in X\}.\)

The set \(X\) has three extreme points \(x_1 = (0, 0, 0)\), \(x_2 = (1, 0, 0)\), and \(x_3 = (0, 2, 0)\), and three extreme directions \(d_1 = (0, 0, 1)\), \(d_2 = (0, \frac{1}{2}, -\frac{1}{2})\), and \(d_3 = (\frac{1}{3}, 0, \frac{2}{3})\). Hence, for \(\theta(u) > -\infty\), we must have (examining the extreme directions) that

\(u \in U \equiv \{(u_1, u_2) : u_2 \ge 1, 2u_1 + u_2 \ge 3, u_1 + 2u_2 \ge 5\}.\)

Hence, any \(u \ge 0\) such that \(u \in U\) will achieve the minimum in (1) at an extreme point, whence,

\(\theta(u) = \min\{-4u_1 - 3u_2, -3u_1 - 3u_2 - 3, -3u_2 - 4\}.\)

Putting (2) and (3) together and simplifying the conditions, we get

\(\theta(u) = \begin{cases} -4u_1 - 3u_2 \text{ if } u_1 \ge 3 \text{ and } u_2 \ge 1 \\ -3u_1 - 3u_2 - 3 \text{ if } \frac{1}{3} \le u_1 \le 3, u_2 \ge 1, 2u_1 + u_2 \ge 3, \text{ and } u_1 + 2u_2 \ge 5 \\ -3u_2 - 4 \text{ if } u_1 \le \frac{1}{3} \text{ and } 2u_1 + u_2 \ge 3 \\ -\infty \text{ otherwise.} \end{cases}\)

- b. In this case, we get

\(\theta(u) = -2u_1 - 3u_2 + \min_{x \in X} \{ (-3 + 2u_1)x_1 + (-2 + u_1)x_2 + (-1 - u_1 + u_2)x_3 \}\)

i.e.,

\(\theta(u) = -2u_1 - 3u_2 + \min \{ (-3 + 2u_1)x_1 + (-2 + u_1)x_2 : x_1 + 2x_2 \le 4, (x_1, x_2) \ge 0 \} + \min \{ (-1 - u_1 + u_2)x_3, x_3 \ge 0 \}.\)

Noting that the extreme points of the polytope in the first minimization problem in \((x_1, x_2)\) are \((0, 0), (4, 0), \text{and } (0, 2)\), and that the second minimization problem yields an optimal objective function value of zero if \(-u_1 + u_2 \ge 1\) and goes to \(-\infty\) otherwise, we get that

\(\theta(u) = -2u_1 - 3u_2 + \min\{0, -10 + 8u_1, -4 + 2u_1\} \text{ if } -u_1 + u_2 \ge 1,\)

and is \(-\infty\) otherwise. Thus,

\(\theta(u) = \begin{cases} -2u_1 - 3u_2 \text{ if } u_1 \ge 2 \text{ and } -u_1 + u_2 \ge 1 \\ -12 + 6u_1 - 3u_2 \text{ if } u_1 \le 4/3 \text{ and } -u_1 + u_2 \ge 1 \\ -4 - 3u_2 \text{ if } 4/3 \le u_1 \le 2 \text{ and } -u_1 + u_2 \ge 1 \\ -\infty \text{ otherwise.} \end{cases}\)

- c. We can select those constraints to define \(X\) that will make the minimization over this set relatively easy, e.g., when the minimization problem decomposes into a finite number of simpler, lower dimensional, independent problems.

### 6.21 Let \(\gamma = \inf\{f(x) : g(x) \le 0, h(x) = 0, x \in X\}\). Readily, \(\gamma\) is a finite number, since \(\overline{x}\) solves Problem P: minimize \(f(x)\) subject to \(g(x) \le 0, h(x) = 0, x \in X\). Moreover, the system

\(f(x) - \gamma < 0, g(x) \le 0, h(x) = 0, x \in X\)

has no solution. By Lemma 6.2.3, it then follows that there exists a nonzero vector \((\overline{u}_0, \overline{u}, \overline{v})\), such that \((\overline{u}_0, \overline{u}) \ge 0\), and

\(\overline{u}_0(f(x) - \gamma) + \overline{u}^T g(x) + \overline{v}^T h(x) \ge 0 \text{ for all } x \in X.\) (1)

That is, \(\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 \gamma\) for all \(x \in X\). But, since \(\overline{x}\) solves Problem P, we have \(\gamma = f(\overline{x})\). Moreover, \(h(\overline{x}) = 0\) and \(g(\overline{x}) \le 0\), so that \(\overline{v}^T h(\overline{x}) = 0\) and \(\overline{u}^T g(\overline{x}) \le 0\). Therefore, for any \(x\) in \(X\)

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 f(\overline{x}) + \overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) = \phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}).\)

This establishes the second inequality. To prove the first inequality, note that for any \(u \ge 0\), we have

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) = (\overline{u} - u)^T g(\overline{x}) + (\overline{v} - v)^T h(\overline{x}) = (\overline{u} - u)^T g(\overline{x}) \ge \overline{u}^T g(\overline{x}).\) (2)

Now, from (1) for \(x = \overline{x}\), since \(f(\overline{x}) = \gamma\), we get \(\overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) \ge 0\), i.e., \(\overline{u}^T g(\overline{x}) \ge 0\). But \(g(\overline{x}) \le 0\) since \(\overline{x}\) is a feasible solution, and \(\overline{u} \ge 0\), which necessarily implies that \(\overline{u}^T g(\overline{x}) = 0\). Thus, (2) implies that for any \(u \ge 0\) and \(v \in R^l\), we have that \(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) \ge 0\). \(\square\)

- 6.23 a. \(\theta(u) = \min\{-2x_1 + 2x_2 + x_3 - 3x_4 + u_1(x_1 + x_2 + x_3 + x_4 - 8) + u_2(x_1 - 2x_3 + 4x_4 - 2) : x \in X\} = \min\{(-2 + u_1 + u_2)x_1 + (2 + u_1)x_2 : x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\} + \min\{(1 + u_1 - 2u_2)x_3 + (-3 + u_1 + 4u_2)x_4 : x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\} - 8u_1 - 2u_2.\)
