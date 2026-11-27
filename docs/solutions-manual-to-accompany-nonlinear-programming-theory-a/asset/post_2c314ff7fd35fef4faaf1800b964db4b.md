
The optimal solution is \(d^2 = [0 \ 3/2]^T\). The solution \(x^2 + d^2\) violates Constraint \(i=2\), and so we need to determine a step length \(\alpha_2 < 1\) as follows:

For Constraint \(i=2\): \(A_2^T d^2 = 3\) and \(b_2 - A_2^T x^2 = 2\).

Therefore, \(\alpha_2 = 2/3\), and \(q=2\). This yields \(W_3 = I_3 = \{2, 3\}\), and \(x^3 = x^2 + \alpha_2 d^2 = [0 \ 0]^T\).

### Iteration 3:

\(x^3 = [0 \ 1]^T\), \(W_3 = I_3 = \{2, 3\}\).

**QP(\(x^3\)):** Minimize \(-4d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2\) subject to \(-d_1 + 2d_2 = 0\), \(d_1 = 0\).

The optimal solution is \(d^3 = [0 \ 0]^T\), where the KKT system for QP(\(x^3\)) at \(d^3\) gives \(v_2 = 1\) and \(v_3 = -5\). Hence, we drop the Constraint \(i=3\) from the working set. This yields

\(W_4 = I_4 = \{2\}\), \(x^4 = x^3 = [0 \ 1]^T\).

### Iteration 4:

\(x^4 = [0 \ 1]^T\), \(W_4 = I_4 = \{2\}\).

**QP(\(x^4\)):** Minimize \(-4d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2\) subject to \(-d_1 + 2d_2 = 0\).

The optimal solution is \(d^4 = [5 \ 5/2]^T\). The solution \(x^4 + d^4\) violates Constraint \(i=1\), only, and so the step length \(\alpha_4\) is computed as

\(\alpha_4 = \frac{b_1 - A_1^T x^4}{A_1^T d^4} = \frac{1}{7.5} = \frac{2}{15}.\)

and \(q = 1\). This yields \(W_5 = I_5 = \{1, 2\}\), and \(x^5 = x^4 + \alpha_4 d^4 = [2/3 \ 4/3]^T\).

### Iteration 5:

\(x^5 = [2/3 \ 4/3]^T\), \(W_5 = I_5 = \{1, 2\}\).

**QP(\(x^5\)):** Minimize \(-\frac{10}{3}d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2\) subject to \(d_1 + d_2 = 0\), \(-d_1 + 2d_2 = 0\).

The optimal solution is \(d^5 = [0 \ 0]^T\), where the KKT system for QP(\(x^5\)) at \(d^5\) gives \(v_1 = 25/9\) and \(v_2 = -4/9\). Hence, we drop Constraint \(i=2\) from the working set, which yields \(W_6 = I_6 = \{1\}\), \(x^6 = x^5 = [2/3 \ 4/3]^T\).

### Iteration 6:

\(x^6 = [2/3 \ 4/3]^T\), \(W_6 = I_6 = \{1\}\).

**QP(\(x^6\)):** Minimize \(-\frac{10}{3}d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2\) subject to \(d_1 + d_2 = 0\).

The optimal solution is \(d^6 = [2/5 \ -2/15]^T\). The solution \(x^6 + d^6 = [4/5 \ 6/5]^T\) satisfies all the constraints of QP, and so we take \(x^7 = [4/5 \ 6/5]^T\), with \(W_7 = I_7 = \{1\}\).

### Iteration 7:

\(x^7 = [4/5 \ 6/5]^T\), \(W_7 = I_7 = \{1\}\).

**QP(\(x^7\)):** Minimize \(-\frac{14}{5}d_1 - \frac{14}{5}d_2 + d_1^2 - 2d_1d_2 + 2d_2^2\)

subject to \(d_1 + d_2 = 0\).

The optimal solution is \(d^7 = [0 \ 0]^T\), where the KKT system for QP(\(x^7\)) at \(d^7\) gives \(v_1 = 14/5\). We therefore stop with \(x^* = [4/5 \ 6/5]^T\) as an optimal solution to Problem QP.

### 11.22
The matrix \(H\) is positive semidefinite, and so \(f(x) = c^T x + \frac{1}{2} x^T H x\) is convex. Since \(f\) is also differentiable, this implies that \(f(x)\) is unbounded from below in \(R^n\) if and only if it does not have a minimizing solution, which happens if and only if no vector \(x\) exists for which \(\nabla f(x) = 0\). Since \(\nabla f(x) = c + Hx\), the proof is complete. \(\square\)

### 11.23
a. Suppose that \(G_r x \le g_r\) is implied by the remaining inequalities \(G_i x \le g_i\), for \(i = 1, ..., \overline{m}, i \ne r\). Let the latter constraints be denoted by \(\overline{G}x \le \overline{g}\). Then we have by LP duality that

\(g_r \ge \max \{ G_r x : \overline{G}x \le \overline{g} \} = \min \{ \overline{g}^T u : u^T \overline{G} = G_r, u \ge 0 \}\).

Hence, since an optimum exists (given feasibility of \(\overline{G}x \le \overline{g}\) and that \(g_r < \infty\)), we have that

there exists \(\overline{u} \ge 0 : \overline{u}^T \overline{G} = G_r\) and \(\overline{g}^T \overline{u} \le g_r\), (1)

Now, for any \(k \in \{1, ..., \overline{m}\}/r\), consider the RLT constraint

\([(g_r - G_r x)(g_k - G_k x)]_L \ge 0 \quad (2)\)

where \([\cdot]_L\) denotes the linearized version of the expression in \([\cdot]\) under the substitution (11.16). We need to show that (2) is implied by the remaining RLT inequalities, which in particular, include the following:

\([(g_k - G_k x)(\overline{g} - \overline{G}x)]_L \ge 0. \quad (3)\)

Taking the inner product of (3) with \(\overline{u} \ge 0\) as given by (1) yields

\([(g_k - G_k x)(\bar{u}^T \bar{g} - G_r x)]_L \ge 0\), i.e., \((g_k - G_k x)\bar{u}^T \bar{g} - [(g_k - G_k x)(G_r x)]_L \ge 0\). (4)

But \(\bar{u}^T \bar{g} \le g_r\) by (1) and \((g_k - G_k x) \ge 0\) by feasibility to the RLT system, and so (4) implies that

\((g_k - G_k x)g_r - [(g_k - G_k x)(G_r x)]_L \ge 0\), i.e., \([(g_k - G_k x)(g_r - G_r x)]_L \ge 0\), or that (2) holds true. \(\square\)

b. For Example 11.28, note that the weighted sum of the defining inequalities

\(\frac{1}{8}(120 - 3x_1 - 8x_2 \ge 0) + \frac{3}{8}(x_1 \ge 0)\) yields \((15 - x_2) \ge 0\) (5)

and so \(x_2 \le 15\) is implied by \(3x_1 + 8x_2 \le 120\) and \(x_1 \ge 0\). Accordingly, in the notation of Part (a), any RLT inequality of the type

\([(15 - x_2)(g_k - G_k x)]_L \ge 0\) (6)

is implied by the remaining RLT inequalities, which, in particular, include the following RLT restrictions:

\([(120 - 3x_1 - 8x_2)(g_k - G_k x)]_L \ge 0\) (7a)

\([x_1(g_k - G_k x)]_L \ge 0\), (7b)

as seen by weighting (7a) and (7b) by 1/8 and 3/8, respectively, as in (5), and summing to get (6).

The 15 RLT inequalities obtained by omitting \((15 - x_2) \ge 0\) from the pairwise products are given by the constraints of LP(\Omega^1) in the solution to Exercise 11.24 below, where this LP yields the same optimal value (and solution) as does LP(\Omega) in Example 11.28.

### 11.24
Consider LP(\Omega'). Since \(x_2 \le 15\) is implied by the second structural constraint, we drop this from the formulation and we consider the following bound-and-constraint-factors:

- \(x_1 \ge 0\)
- \(x_2 \ge 0\)
- \(24 - x_1 \ge 0\)
- \(24 + 3x_1 - 4x_2 \ge 0\)
- \(120 - 3x_1 - 8x_2 \ge 0.\)

Taking pairwise products of these factors (systematically) including self-products produces \(\binom{5+1}{2} = \binom{6}{2} = 15\) constraints to yield the following formulation (note that the above restrictions are all implied by the constraints of LP(\Omega')):

LP(\Omega'): Minimize \(-w_{11} - w_{22} + 24x_1 - 144\)
subject to
\(w_{11} \ge 0\)
\(w_{12} \ge 0\)
\(24x_1 - w_{11} \ge 0\)
\(24x_1 + 3w_{11} - 4w_{12} \ge 0\)
\(120x_1 - 3w_{11} - 8w_{12} \ge 0\)
\(w_{22} \ge 0\)
\(24x_2 - w_{12} \ge 0\)
\(24x_2 + 3w_{12} - 4w_{22} \ge 0\)
\(120x_2 - 3w_{12} - 8w_{22} \ge 0\)
\(576 + w_{11} - 48x_1 \ge 0\)
\(576 + 48x_1 - 96x_2 - 3w_{11} + 4w_{12} \ge 0\)
\(2880 - 192x_1 + 192x_2 + 3w_{11} + 8w_{12} \ge 0\)
\(576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0\)
\(2880 + 288x_1 - 672x_2 - 9w_{11} - 12w_{12} + 32w_{22} \ge 0\)
\(14400 + 9w_{11} + 64w_{22} - 720x_1 - 1920x_2 + 48w_{12} \ge 0.\)

The optimal solution is given by \((\bar{x}_1, \bar{x}_2, \bar{w}_{11}, \bar{w}_{12}, \bar{w}_{22}) = (8, 6, 192, 48, 72)\), with \(v[\text{LP}(\Omega^1)] = -216\). The solution \((\bar{x}_1, \bar{x}_2) = (8, 6)\) is a feasible solution to the original problem NQP with objective value \(-52\). Hence currently, \((x_1^*, x_2^*) = (8, 6)\), with \(v^* = -52\) and \(LB = -216\). As in Example 11.28, we branch on \(x_1\) at the value \(8 \in (0, 24)\) to obtain the following partitioning:

![](img/6b84752ac7161b874f009dbcdcb468d6_161_0.png)

### Formulation of LP(\Omega^2)

Consider the following bound-and constraint-factor restrictions:

- \(x_1 \ge 0\) (1a)
- \(x_2 \ge 0\) (1b)
- \(8 - x_1 \ge 0\) (1c)
- \(24 + 3x_1 - 4x_2 \ge 0\) (1d)

Note that (1d) and (1c) imply that \(x_2 \le 12\) (hence, \(x_2 \le 15\) is implied), and that (1c) and \(x_2 \le 12\) imply that \(3x_1 + 8x_2 \le 24 + 96 = 120\). Hence for LP(\Omega^2), we only need to consider the \(\binom{4+1}{2} = 10\) pairwise products of (1a – d), including self-products. This yields the following formulation:

LP(\Omega^2): Minimize \(-w_{11} - w_{22} + 24x_1 - 144\)
subject to \(w_{11} \ge 0\)
\(w_{12} \ge 0\)
\(8x_1 - w_{11} \ge 0\)
\(24x_1 + 3w_{11} - 4w_{12} \ge 0\)
\(w_{22} \ge 0\)
\(8x_2 - w_{12} \ge 0\)
\(24x_2 + 3w_{12} - 4w_{22} \ge 0\)
\(64 + w_{11} - 16x_1 \ge 0\)
\(192 - 32x_2 - 3w_{11} + 4w_{12} \ge 0\)
\(576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0.\)

The optimal solution to LP(\Omega^2) is given by \((\overline{x}_1, \overline{x}_2, \overline{w}_{11}, \overline{w}_{12}, \overline{w}_{22}) = (0, 6, 0, 0, 36)\) with \(v[\text{LP}(\Omega^2)] = -180\). The solution \((\overline{x}_1, \overline{x}_2) = (0, 6)\) is feasible to NQP with objective value \(-180\). Hence, since \(-180 < -52\), we update \((x_1^*, x_2^*) = (0, 6)\) and \(v^* = -180\), and we fathom Node 2.

### Formulation of LP(\Omega^3)

Consider the following bound-and constraint-factors:

- \(x_1 - 8 \ge 0\) (2a)
- \(x_2 \ge 0\) (2b)
- \(24 - x_1 \ge 0\) (2c)
- \(24 + 3x_1 - 4x_2 \ge 0\) (2d)
- \(120 - 3x_1 - 8x_2 \ge 0.\) (2e)

Note that these imply all the original restrictions of the problem except for \(x_1 \ge 0\), which is implied by (2a), and \(x_2 \le 15\), which is implied by (2a) and (2e), where the latter actually yield \(x_2 \le 12\). Hence, taking pairwise products of (2a) - (2e), including self-products, produces the following model with \(\binom{6}{2} = 15\) constraints:

LP(\Omega^3): Minimize \(-w_{11} - w_{22} + 24x_1 - 144\)
subject to \(64 + w_{11} - 16x_1 \ge 0\)
\(w_{12} - 8x_2 \ge 0\)
\(32x_1 - w_{11} - 192 \ge 0\)
