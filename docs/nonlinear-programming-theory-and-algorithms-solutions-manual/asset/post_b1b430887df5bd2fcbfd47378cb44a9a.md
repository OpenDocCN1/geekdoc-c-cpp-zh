
24x_1 + 3w_{11} - 4w_{12} \ge 0
w_{22} \ge 0
8x_2 - w_{12} \ge 0
24x_2 + 3w_{12} - 4w_{22} \ge 0
64 + w_{11} - 16x_1 \ge 0
192 - 32x_2 - 3w_{11} + 4w_{12} \ge 0
576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0.

The optimal solution to LP(\(\Omega^2\)) is given by \((\overline{x}_1, \overline{x}_2, \overline{w}_{11}, \overline{w}_{12}, \overline{w}_{22}) = (0, 6, 0, 0, 36)\) with \(v[\text{LP}(\Omega^2)] = -180\). The solution \((\overline{x}_1, \overline{x}_2) = (0, 6)\) is feasible to NPQ with objective value -180. Hence, since \(-180 < -52\), we update \((x_1^*, x_2^*) = (0, 6)\) and \(v^* = -180\), and we fathom Node 2.

## Formulation of LP(\(\Omega^3\))

Consider the following bound-and constraint-factors:

- 1. \(x_1 - 8 \ge 0\) (2a)
- 2. \(x_2 \ge 0\) (2b)
- 3. \(24 - x_1 \ge 0\) (2c)
- 4. \(24 + 3x_1 - 4x_2 \ge 0\) (2d)
- 5. \(120 - 3x_1 - 8x_2 \ge 0.\) (2e)

Note that these are all the original restrictions of the problem except for \(x_1 \ge 0\), which is implied by (2a), and \(x_2 \le 15\), which is implied by (2a) and (2e), where the latter actually yield \(x_2 \le 12\). Hence, taking pairwise products of (2a) - (2e), including self-products, produces the following model with \(\binom{6}{2} = 15\) constraints:

LP(\(\Omega^3\)) : Minimize \(-w_{11} - w_{22} + 24x_1 - 144\)
subject to
\(64 + w_{11} - 16x_1 \ge 0\)
\(w_{12}^2 - 8x_2 \ge 0\)
\(32x_1 - w_{11} - 192 \ge 0\)
- \(3w_{11} - 4w_{12} + 32x_2 - 192 \ge 0\)
- \(144x_1 + 64x_2 - 3w_{11} - 8w_{12} - 960 \ge 0\)
- \(w_{22} \ge 0\)
- \(24x_1 - w_{12} \ge 0\)
- \(24x_2 + 3w_{12} - 4w_{22} \ge 0\)
- \(120x_2 - 3w_{12} - 8w_{22} \ge 0\)
- \(576 + w_{11} - 48x_1 \ge 0\)
- \(576 + 48x_1 - 96x_2 - 3w_{11} + 4w_{12} \ge 0\)
- \(2880 - 192x_1 + 192x_2 + 3w_{11} + 8w_{12} \ge 0\)
- \(576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0\)
- \(2880 + 288x_1 - 672x_2 - 9w_{11} - 12w_{12} + 32w_{22} \ge 0\)
- \(14400 + 9w_{11} + 64w_{22} - 720x_1 - 1920x_2 + 48w_{12} \ge 0.\)

The optimal solution to LP(\(\Omega^3\)) is given by \((\bar{x}_1, \bar{x}_2, \bar{w}_{11}, \bar{w}_{12}, \bar{w}_{22}) = (24, 6, 576, 144, 36)\) with objective value \(v(\text{LP}(\Omega^3)) = -180\). Also, the feasible solution \((\bar{x}_1, \bar{x}_2) = (24, 6)\) yields an objective value of -180 in Problem NPQ. Hence, we fathom Node 3 as well, and the solutions \((x_1^*, x_2^*)\) equal to (0, 6) or (24, 6) are alternative optimal solutions to Problem NPQ of objective value -180.

## 11.36 By substituting \(\Delta_j = \mu_{j+1} - \mu_j\) as given in Exercise 11.35 in the \(\delta\)-form: we obtain the following representation for x:

```
x = \mu_1 + \sum_{j=1}^{k-1} (\mu_{j+1} - \mu_j) \delta_j = \mu_1 + \sum_{j=2}^{k-1} \mu_j \delta_{j-1} + \mu_k \delta_{k-1} - \sum_{j=2}^{k-1} \mu_j \delta_j - \mu_1 \delta_1
= \mu_1(1 - \delta_1) + \sum_{j=2}^{k-1} \mu_j (\delta_{j-1} - \delta_j) + \mu_k \delta_{k-1}.
```

Hence,

```
x = \sum_{j=1}^{k-1} \mu_j (\delta_{j-1} - \delta_j) + \mu_k \delta_{k-1}. \quad (1)
```

where \(\delta_0 \equiv 1\). Therefore, the equations representing x in the \(\lambda\)-form and in the \(\delta\)-form are equivalent if \(\delta_j, j=1..k\), is as given in the exercise.

Next, define a \( k \times k \) matrix \( T = [t_{ij}] \), where \( t_{ii} = 1 \) for \( i = 1, \dots, k \), \( t_{i,i+1} = -1 \) for \( i = 1, \dots, k-1 \), and \( t_{ij} = 0 \) otherwise. Then, \( \lambda = T\delta \) where \( \lambda = (\lambda_1, \dots, \lambda_k)' \) and \( \delta = (\delta_0, \delta_1, \dots, \delta_{k-1})' \). The matrix \( T \) is upper triangular with ones along the diagonal, and is therefore invertible.

To see how the other restrictions in \( \lambda \) and \( \delta \) are related via this relationship, note that because \( \delta_0 = 1 \), \( 0 \le \delta_j \le 1 \) for \( j = 1, \dots, k-1 \), and because \( \delta_i = 0 \) implies that \( \delta_j = 0 \) for all \( j > i \), we have that all elements of the vector \( \lambda \) computed via \( \lambda = T\delta \) lie in the interval \( [0, 1] \). Moreover, \( e' \lambda = e' T\delta = \delta_0 = 1 \), where \( e \) is a conformable vector of ones. Also, since \( \delta = T^{-1}\lambda \), where \( T^{-1} \) is an upper triangular matrix whose diagonal entries and all entries above it are equal to 1, we obtain \( \delta_0 = 1 \) and \( 0 \le \delta_j \le 1 \) for \( j = 1, \dots, k-1 \) whenever \( \lambda_j \ge 0 \) for \( j = 1, \dots, k \) and \( \sum_{j=1}^k \lambda_j = 1 \). What remains to be verified is that the two nonlinear requirements are also equivalent.

Consider the requirement “ \( \lambda_p \lambda_q = 0 \) if \( \mu_p \) and \( \mu_q \) are not adjacent,” and suppose that for some \( p \in \{1, \dots, k-1\} \) we have \( \lambda_p > 0 \) and \( \lambda_{p+1} > 0 \). Then \( \lambda_j = 0 \) for the remaining indices \( j \). From the relationship between \( \lambda \) and \( \delta \) (in particular, using \( \delta = T^{-1}\lambda \)) we then obtain

\(\delta_j = 1\) for \( j = 0, 1, \dots, p-1 \)
\(\delta_p = \lambda_{p+1} = 1 - \lambda_p\), and
\(\delta_{p+r} = 0\) for \( r = 1, \dots, k-p \).

Also, if \( \lambda_p = 1 \) for some \( p \in \{1, \dots, k\} \) and \( \lambda_j = 0 \) for all \( j \neq p \), then \( \delta_j = 1 \) for \( j \le p \), and \( \delta_j = 0 \) for \( j > p \). Thus the requirement “ \( \delta_i > 0 \) implies that \( \delta_j = 1 \) for \( j < i \)” is met.

It can be shown similarly by viewing the form of \( \lambda = T\delta \) that if \( \delta_j, j = 0, 1, \dots, k-1 \), satisfy the restriction that “ \( \delta_j > 0 \) implies that \( \delta_j = 1 \) for \( j \)", then \(\hat{\lambda}_j, j=1,\dots,k\), are such that "\(\hat{\lambda}_p \hat{\lambda}_q = 0\) if \(\mu_p\) and \(\mu_q\) are not adjacent." Therefore, the two requirements are equivalent. This completes the proof of the equivalence of the two representations.

### 11.4.1

In the case of linear fractional programs, if the feasible region is not bounded, then an optimal solution may not exist. This does not necessarily mean that the objective function (to be minimized) is unbounded below. As opposed to linear programs we may be faced with the case where the objective function is bounded but does not attain its lower bound on the feasible region.

In particular, consider the line search along the direction identified in the exercise. Without loss of generality, suppose that the objective function \(f(x) = (p^T x + \alpha)/(q^T x + \beta)\) satisfies \(q^T x + \beta > 0\) for all \(x \in X = \{x : Ax = b, x \ge 0\}\). Consider the solution \(\bar{x}\) at which the search direction \(d = [d_B; d_N]\) satisfies \(d_N = e_j\) and \(d_B = -B^{-1} a_j \ge 0\), where \(e_j\) is the \(j\)th unit vector, so that \(d\) is a recession direction of \(X\). We then have

\(\theta(\lambda) \equiv f(\bar{x} + \lambda d) = \frac{p_B^T(\bar{x}_B + \lambda d_B) + p_N^T(\bar{x}_N + \lambda d_N) + \alpha}{q_B^T(\bar{x}_B + \lambda d_B) + q_N^T(\bar{x}_N + \lambda d_N) + \beta} = \frac{p_B^T \bar{x}_B + p_N^T \bar{x}_N + \alpha + \lambda [p_{N_j} - p_B^T B^{-1} a_j]}{q_B^T \bar{x}_B + q_N^T \bar{x}_N + \beta + \lambda [q_{N_j} - q_B^T B^{-1} a_j]}\)

i.e., in obvious notation, \(\theta(\lambda)\) is of the form

\(\theta(\lambda) \equiv f(\bar{x} + \lambda d) = \frac{p_0 + \lambda \bar{p}_j}{q_0 + \lambda \bar{q}_j}, \quad \text{where } \bar{q}_j \ge 0 \quad (1)\)

since \(q_0 + \lambda \bar{q}_j > 0, \forall \lambda \ge 0\). Note also from (1) that

\(\theta'(\lambda) = \frac{q_0 \bar{p}_j - p_0 \bar{q}_j}{[q_0 + \lambda \bar{q}_j]^2} < 0, \quad \forall \lambda \ge 0 \text{ by Lemma 11.4.2.} \quad (2)\)

Now, consider the following two cases:

Case (i): \(\bar{q}_j = 0\). In this case, since \(q_0 = q^T \bar{x} + \beta > 0\), we get from (2) that \(\bar{p}_j < 0\), and so this implies from (1) that \(\theta(\lambda) \to -\infty\) as \(\lambda \to \infty\), and the objective value is indeed unbounded by moving from \(\bar{x}\) along the direction \(d\).

Case (ii): \(\bar{q}_j > 0\). In this case, \(\theta(\lambda) \to \bar{p}_j / \bar{q}_j\), where from (2), we get \(-\infty < \bar{p}_j / \bar{q}_j < p_0/q_0 = f(\bar{x})\). Hence, in this case, the objective value decreases toward the finite lower bounding value \(\bar{p}_j / \bar{q}_j\) as \(\lambda \to \infty\).

## 11.42

- a. For any \(\lambda'_1\) and \(\lambda'_2 \in R\), and for any \(\alpha \in [0, 1]\) we have

```
\(\theta(\alpha \lambda'_1 + (1-\alpha)\lambda'_2) = f[x + (\alpha \lambda'_1 + (1-\alpha)\lambda'_2)d]\)
\(= f[\alpha x + (1-\alpha)x + (\alpha \lambda'_1 + (1-\alpha)\lambda'_2)d]\)
\(= f[\alpha(x + \lambda'_1 d) + (1-\alpha)(x + \lambda'_2 d)]\)
\(\ge \min \{f(x + \lambda'_1 d), f(x + \lambda'_2 d)\} = \min \{\theta(\lambda'_1), \theta(\lambda'_2)\}.\)
```

Here, the above inequality follows from the assumed quasiconcavity of the function \(f(x)\). The foregoing derivation shows that the function \(\theta(\lambda)\) is also quasiconcave.

- b. From Theorem 3.5.3, we can conclude that the minimum of the function \(f(x + \lambda d)\) over an interval \([0, b]\) must occur at one of the two endpoints. However, at \(\lambda = 0\) we have \(\theta'(0) = \nabla f(x)' d < 0\), and so the minimum value must occur for \(\lambda = b\).

- c. By Lemma 11.4.1, the given fractional function is quasiconcave, and so from Part (b), in the case of the convex simplex method, the linear search process reduces to evaluating \(\lambda'_{max}\), and then directly setting \(\lambda'_k\) equal to \(\lambda'_{max}\). (Also, see Lemma 11.4.2 for a related argument.)

## 11.47

By defining \(x_0 \equiv f_2(x)\), we obtain the following equivalent problem:

```
Minimize \(f_1(x) + x_0^{-1} f_3(x)\)
subject to \(x_0 = f_2(x)\).
```
