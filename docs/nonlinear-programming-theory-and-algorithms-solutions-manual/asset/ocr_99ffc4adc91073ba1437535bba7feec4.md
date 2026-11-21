<i," then \(\hat{\lambda}_j, j=1,..k\), are such that "\(\hat{\lambda}_p \hat{\lambda}_q = 0\) if \(\mu_p\) and \(\mu_q\) are not adjacent." Therefore, the two requirements are equivalent. This completes the proof of the equivalence of the two representations.

**11.4.1** In the case of linear fractional programs, if the feasible region is not bounded, then an optimal solution may not exist. This does not necessarily mean that the objective function (to be minimized) is unbounded below. As opposed to linear programs we may be faced with the case where the objective function is bounded but does not attain its lower bound on the feasible region.

In particular, consider the line search along the direction identified in the exercise. Without loss of generality, suppose that the objective function \(f(x) = (p^T x + \alpha)/(q^T x + \beta)\) satisfies \(q^T x + \beta > 0\) for all \(x \in X = \{x : Ax = b, x \ge 0\}\). Consider the solution \(\bar{x}\) at which the search direction \(d = [d_B; d_N]\) satisfies \(d_N = e_j\) and \(d_B = -B^{-1} a_j \ge 0\), where \(e_j\) is the \(j\)th unit vector, so that \(d\) is a recession direction of \(X\). We then have

\(\theta(\lambda) \equiv f(\bar{x} + \lambda d) = \frac{p_B^T(\bar{x}_B + \lambda d_B) + p_N^T(\bar{x}_N + \lambda d_N) + \alpha}{q_B^T(\bar{x}_B + \lambda d_B) + q_N^T(\bar{x}_N + \lambda d_N) + \beta} = \frac{p_B^T \bar{x}_B + p_N^T \bar{x}_N + \alpha + \lambda [p_{N_j} - p_B^T B^{-1} a_j]}{q_B^T \bar{x}_B + q_N^T \bar{x}_N + \beta + \lambda [q_{N_j} - q_B^T B^{-1} a_j]}\)

i.e., in obvious notation, \(\theta(\lambda)\) is of the form

\(\theta(\lambda) \equiv f(\bar{x} + \lambda d) = \frac{p_0 + \lambda \bar{p}_j}{q_0 + \lambda \bar{q}_j}, \quad \text{where } \bar{q}_j \ge 0 \quad (1)\)

since \(q_0 + \lambda \bar{q}_j > 0, \forall \lambda \ge 0\). Note also from (1) that

\(\theta'(\lambda) = \frac{q_0 \bar{p}_j - p_0 \bar{q}_j}{[q_0 + \lambda \bar{q}_j]^2} < 0, \quad \forall \lambda \ge 0 \text{ by Lemma 11.4.2.} \quad (2)\)

Now, consider the following two cases: