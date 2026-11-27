For the example, we have \(\theta_1 = 4, \theta_2 = 1, \theta_3 = 7, a_{23} = -1, a_{31} = 3, a_{12} = -2, b_{23} = -7, b_{31} = 15, \text{and } b_{12} = -8\). Hence, we get

\(\overline{\lambda} = \frac{1}{2} \cdot \frac{(-7)(4) + (15)(1) + (-8)(7)}{(-1)(4) + (3)(1) + (-2)(7)} = 2.3.\)

In order to show that \(\lambda'_1 < \overline{\lambda} < \lambda'_3\) when \((\lambda'_1, \lambda'_2, \lambda'_3)\) satisfies the TPP, first of all, note that by differentiating (1), we get (upon performing some algebra) that

\(q^*(\lambda) = \frac{2[(\theta_2 - \theta_3)(\lambda_3 - \lambda'_1) + (\theta_1 - \theta_2)(\lambda'_3 - \lambda'_2)]}{(\lambda_2 - \lambda'_1)(\lambda_3 - \lambda'_1)(\lambda'_3 - \lambda'_2)}, \quad (2)\)

where the denominator in (2) is positive since \(\lambda'_1 < \lambda_2 < \lambda'_3\), and the numerator is positive because of the TPP. Hence, \(q(\lambda)\) is strictly convex, and so \(\overline{\lambda}\) is its unique minimizer. Moreover, we get from (1) that (after some algebra)

\(q'(\lambda'_1) = \frac{(\theta_2 - \theta_1)(\lambda'_3 - \lambda_2)(\lambda_2 + \lambda_3 - 2\lambda'_1) + (\theta_2 - \theta_3)(\lambda_2 - \lambda'_1)^2}{(\lambda_2 - \lambda'_1)(\lambda_3 - \lambda'_1)(\lambda'_3 - \lambda_2)} \quad (3)\)

In (3), note that all the factors involving the \(\lambda\)-variables are positive and that \((\theta_2 - \theta_1) \le 0\) and \((\theta_2 - \theta_3) \le 0\), with at least one inequality strict by the TPP. Hence, \(q'(\lambda'_1) < 0\) and so \(q\) is strictly decreasing at \(\lambda'_1\). Likewise, it can be verified that \(q'(\lambda'_3) > 0\) and so \(q\) is strictly increasing at \(\lambda'_3\). Since \(q'(\overline{\lambda}) = 0\) and \(q\) is strictly convex, we conclude that \(\lambda'_1 < \overline{\lambda} < \lambda'_3\).

+   a. We can start with \(\lambda_1 = 0\) and \(\theta_1 = \theta(0)\). Assuming that the direction \(d\) defining \(\theta(\lambda)\) is one of descent (else this procedure will determine a sequence for \(\lambda_2\) that approaches zero), we can take a trial step \(\hat{\lambda} > 0\) and compute \(\hat{\theta} = \theta(\hat{\lambda})\).

Case (i): \(\hat{\theta} \ge \theta_1\). In this case, we let \(\lambda_3 = \hat{\lambda}, \theta_3 = \hat{\theta}\), and we continue bisecting the interval \([\lambda_1, \lambda_3]\), moving toward \(\lambda_1\), until we find a bisection point \(\tilde{\lambda}\) such that \(\tilde{\theta} \equiv \theta(\tilde{\lambda}) < \theta_1\) (which exists since \(d\) is a