
enough), we have that there exists a Lagrange multiplier \( u_n \) such that for each \( n \), we get

\( y_n + u_n (y_n - x_n) = 0 \quad (4) \)
\( \|y_n - x_n\| \le z_n \quad (5) \)
\( u_n \ge 0, u_n [\|y_n - x_n\| - z_n] = 0. \quad (6) \)

Now, if \( \bar{y} = \bar{x} \), then since \( \bar{z} > 0 \), (6) implies that in the limit, \( \{u_n\} \to \bar{u} \equiv 0 \). Otherwise, (4) yields that \( \{u_n\} \to \bar{u} \) where \( \bar{u} = \|\bar{y}\| / \|\bar{x} - \bar{y}\| \). In any case, the limit \( \bar{u} \) of \( \{u_n\} \) exists, and so taking limits in (4) - (6) as \( n \to \infty \), we get

\( \bar{y} + \bar{u}(\bar{y} - \bar{x}) = 0, \|\bar{y} - \bar{x}\| \le \bar{z}, \bar{u} \ge 0, \bar{u}[\|\bar{y} - \bar{x}\| - \bar{z}] = 0. \quad (7) \)

This means that \( \bar{y} \) satisfies the KKT conditions of

\( \min \frac{1}{2} \|w\|^2 : \frac{1}{2} \|w - \bar{x}\|^2 \le \frac{\bar{z}^2}{2}, \text{ i.e., } \bar{y} \text{ solves this (convex) program, and so (2) holds. } \square \)

7.19 See the proof of Lemma 5.1, and the comments that follow it in Nonlinear Programming by Willard I. Zangwill, Prentice Hall, Inc., Englewood Cliffs, NJ, 1969.

## 8.10

a. (\(\Rightarrow\)) Under the given assumptions, we have that: there exists \(\bar{\lambda} \in [a, b]\) such that \(\theta(\bar{\lambda}) \le \theta(\lambda)\) for all \(\lambda \in [a, b]\), and for any \(\lambda_1, \lambda_2 \in [a, b]\) such that \(\lambda_1 < \lambda_2\), we have:

- (1) if \(\lambda_2 \ge \bar{\lambda}\) then \(\theta(\lambda_1) > \theta(\lambda_2)\)

- (2) if \(\lambda_1 \ge \bar{\lambda}\) then \(\theta(\lambda_1) < \theta(\lambda_2)\).

Let \(\lambda_1\) and \(\lambda_2\) be any two distinct values in the interval \([a, b]\). Without loss of generality, assume that \(\lambda_1 < \lambda_2\). Furthermore, let \(\hat{\lambda} \in (\lambda_1, \lambda_2)\). We need to show that \(\theta(\hat{\lambda}) < \max\{\theta(\lambda_1), \theta(\lambda_2)\}\) for any \(\hat{\lambda} \in (\lambda_1, \lambda_2)\).

If \(\lambda_2 \le \bar{\lambda}\), then by (1) we have that \(\max\{\theta(\lambda_1), \theta(\lambda_2)\} = \theta(\lambda_1)\). Moreover, (1) yields \(\theta(\hat{\lambda}) < \theta(\lambda_1)\) because \(\lambda_1 < \hat{\lambda} < \bar{\lambda}\). Therefore, \(\theta(\hat{\lambda}) < \max\{\theta(\lambda_1), \theta(\lambda_2)\}\).

If \(\lambda_1 \ge \bar{\lambda}\), then by (2) we have that \(\max\{\theta(\lambda_1), \theta(\lambda_2)\} = \theta(\lambda_2)\), and furthermore, (2) again yields \(\theta(\hat{\lambda}) < \theta(\lambda_2)\) because \(\lambda_2 > \hat{\lambda} > \bar{\lambda}\).

Finally, if \(\lambda_1 < \bar{\lambda} < \lambda_2\), then \(\hat{\lambda}\) must be either in the interval \((\lambda_1, \bar{\lambda}]\) or else in the interval \([\bar{\lambda}, \lambda_2)\). In the latter case, we have \(\theta(\hat{\lambda}) < \theta(\lambda_2) \le \max\{\theta(\lambda_1), \theta(\lambda_2)\}\) by the above property (2). In the former case, the above property (1) yields \(\theta(\hat{\lambda}) < \theta(\lambda_1) \le \max\{\theta(\lambda_1), \theta(\lambda_2)\}\). Therefore, \(\theta(\hat{\lambda}) < \max\{\theta(\lambda_1), \theta(\lambda_2)\}\) for any \(\hat{\lambda} \in (\lambda_1, \lambda_2)\), which proves that \(\theta(\lambda)\) is strongly quasiconvex over the interval \([a, b]\).

(\(\Leftarrow\)) Suppose that \(\theta(\lambda)\) is strongly quasiconvex over the interval \([a, b]\) and attains its minimum value over this interval at \(\bar{\lambda}\). Note that the minimizer \(\bar{\lambda}\) is necessarily unique. Consider any two values \(\lambda_1\) and \(\lambda_2\) in the interval \([a, b]\) such that \(\lambda_1 < \lambda_2\). If \(\lambda_2 = \bar{\lambda}\) or \(\lambda_1 = \bar{\lambda}\), then we readily have \(\theta(\lambda_1) > \theta(\lambda_2)\) or \(\theta(\lambda_2) > \theta(\lambda_1)\), respectively, because \(\bar{\lambda}\) is the unique minimizer of \(\theta(\lambda)\) over the interval \([a, b]\). If \(\lambda_1 > \bar{\lambda}\), then \(\lambda_1 \in (\bar{\lambda}, \lambda_2)\), and \(\theta(\lambda_1) < \max\{\theta(\bar{\lambda}), \theta(\lambda_2)\} = \theta(\lambda_2)\). The last inequality follows from the assumed strong quasiconvexity of \(\theta(\lambda)\), and the equality follows from the assumption that \(\bar{\lambda}\) minimizes \(\theta(\lambda)\) over \([a, b]\). If \(\lambda_2 < \bar{\lambda}\), then \(\lambda_2 \in (\lambda_1, \bar{\lambda})\), and by similar arguments we obtain \(\theta(\lambda_2) < \max\{\theta(\lambda_1), \theta(\bar{\lambda})\} = \theta(\lambda_1)\). This proves that \(\theta(\lambda)\) is strongly unimodal over the interval \([a, b]\). \(\square\)

b. The proof of this part follows basically the same type of arguments as in Part (a).

## 8.11

The quadratic function \(q(\lambda) = a\lambda^2 + b\lambda + c\) passing through the points \((\lambda_i, \theta_i), i=1, 2, 3\), in the function-space implies that

\(a\lambda_1^2 + b\lambda_1 + c = \theta_1\)
\(a\lambda_2^2 + b\lambda_2 + c = \theta_2\)
\(a\lambda_3^2 + b\lambda_3 + c = \theta_3.\)

Solving for \((a, b, c)\) yields the function as stated (which is in the form of a Lagrangian Interpolation Polynomial, and is readily verified to yield \(q(\lambda_i) = \theta_i, \forall i=1,2,3\)).

Furthermore, we have

\(q'(\lambda) = \frac{\theta_1(2\lambda - \lambda_2 - \lambda_3)}{(\lambda_1 - \lambda_2)(\lambda_1 - \lambda_3)} + \frac{\theta_2(2\lambda - \lambda_1 - \lambda_3)}{(\lambda_2 - \lambda_1)(\lambda_2 - \lambda_3)} + \frac{\theta_3(2\lambda - \lambda_1 - \lambda_2)}{(\lambda_3 - \lambda_1)(\lambda_3 - \lambda_2)} = 0 \quad (1)\)

when \(\theta_1[2\lambda - (\lambda_2 + \lambda_3)](\lambda_2 - \lambda_3) + \theta_2[2\lambda - (\lambda_1 + \lambda_3)](\lambda_3 - \lambda_1) + \theta_3[2\lambda - (\lambda_1 + \lambda_2)](\lambda_1 - \lambda_2) = 0\).

Defining \(a_y\) and \(b_y\) as in the exercise, this yields

\(2\lambda[\theta_{a_{23}} + \theta_{a_{31}} + \theta_{a_{12}}] = \theta_1 b_{23} + \theta_2 b_{31} + \theta_3 b_{12}, \quad \text{i.e., } \lambda = \bar{\lambda} \text{ as defined in the exercise.}\)

For the example, we have \(\theta_1 = 4, \theta_2 = 1, \theta_3 = 7, a_{23} = -1, a_{31} = 3, a_{12} = -2, b_{23} = -7, b_{31} = 15, \text{and } b_{12} = -8\). Hence, we get

\(\overline{\lambda} = \frac{1}{2} \cdot \frac{(-7)(4) + (15)(1) + (-8)(7)}{(-1)(4) + (3)(1) + (-2)(7)} = 2.3.\)

In order to show that \(\lambda'_1 < \overline{\lambda} < \lambda'_3\) when \((\lambda'_1, \lambda'_2, \lambda'_3)\) satisfies the TPP, first of all, note that by differentiating (1), we get (upon performing some algebra) that

\(q''(\lambda) = \frac{2[(\theta_2 - \theta_3)(\lambda_3 - \lambda'_1) + (\theta_1 - \theta_2)(\lambda'_3 - \lambda'_2)]}{(\lambda_2 - \lambda'_1)(\lambda_3 - \lambda'_1)(\lambda'_3 - \lambda'_2)}, \quad (2)\)

where the denominator in (2) is positive since \(\lambda'_1 < \lambda_2 < \lambda'_3\), and the numerator is positive because of the TPP. Hence, \(q(\lambda)\) is strictly convex, and so \(\overline{\lambda}\) is its unique minimizer. Moreover, we get from (1) that (after some algebra)

\(q'(\lambda'_1) = \frac{(\theta_2 - \theta_1)(\lambda'_3 - \lambda_2)(\lambda_2 + \lambda_3 - 2\lambda'_1) + (\theta_2 - \theta_3)(\lambda_2 - \lambda'_1)^2}{(\lambda_2 - \lambda'_1)(\lambda_3 - \lambda'_1)(\lambda'_3 - \lambda_2)} \quad (3)\)

In (3), note that all the factors involving the \(\lambda\)-variables are positive and that \((\theta_2 - \theta_1) \le 0\) and \((\theta_2 - \theta_3) \le 0\), with at least one inequality strict by the TPP. Hence, \(q'(\lambda'_1) < 0\) and so \(q\) is strictly decreasing at \(\lambda'_1\). Likewise, it can be verified that \(q'(\lambda'_3) > 0\) and so \(q\) is strictly increasing at \(\lambda'_3\). Since \(q'(\overline{\lambda}) = 0\) and \(q\) is strictly convex, we conclude that \(\lambda'_1 < \overline{\lambda} < \lambda'_3\).

- a. We can start with \(\lambda_1 = 0\) and \(\theta_1 = \theta(0)\). Assuming that the direction \(d\) defining \(\theta(\lambda)\) is one of descent (else this procedure will determine a sequence for \(\lambda_2\) that approaches zero), we can take a trial step \(\hat{\lambda} > 0\) and compute \(\hat{\theta} = \theta(\hat{\lambda})\).

Case (i): \(\hat{\theta} \ge \theta_1\). In this case, we let \(\lambda_3 = \hat{\lambda}, \theta_3 = \hat{\theta}\), and we continue bisecting the interval \([\lambda_1, \lambda_3]\), moving toward \(\lambda_1\), until we find a bisection point \(\tilde{\lambda}\) such that \(\tilde{\theta} \equiv \theta(\tilde{\lambda}) < \theta_1\) (which exists since \(d\) is a
