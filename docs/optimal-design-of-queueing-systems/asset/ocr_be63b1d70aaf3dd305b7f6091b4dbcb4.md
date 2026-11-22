for the special case in which \(\mu_i\) does not depend on \(i\). We therefore have the following theorem.

# **Theorem 4.13** Consider a multiclass M/GI/1 queue operating under the nonpreemptive h-\(\mu\) rule. Suppose the work requirements in each class are exponentially distributed and that the mean \(\mu_i^{-1}\) does not depend on \(i \in M\): \(\mu_i = \mu, i \in M\). Then the total-waiting-cost function,

\(\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),\)

is jointly convex in \(\lambda \in A\), and hence the objective function for the social optimization problem,

\(\mathcal{U}(\lambda) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),\)

is jointly concave in \(\lambda \in A\).

# 4.7.3.5 Numerical examples

We now give several numerical examples for a multiclass queue operating under a priority discipline. We shall focus exclusively on a two-class M/GI/1 queue with linear waiting costs, a preemptive-resume discipline, and exponential work requirements. We assume equal service rates (\(\mu_i = \mu, i \in M\)), so that we have a multiclass \(M/M/1\) queue. As usual we shall restrict attention to the case \(m=2\). Without loss of generality, we assume that \(\mu=1\).

Our examples confirm the results in the previous section: that the objective function for social optimization is always jointly concave in \(\lambda\) when the \(h\)-\(\mu\) rule is used. We also give examples in which the priority discipline in effect is not the \(h\)-\(\mu\) rule and show that in this case the objective function for social optimization may not be jointly concave in \(\lambda\).

We shall restrict attention to the case of linear utility functions. Suppose \(U_i(\lambda_i) = r_i \lambda_i\), where \(r_i \ge 0, i = 1, 2\).

The social optimization problem takes the form:

\(\begin{aligned} \max_{\{\lambda_1, \lambda_2\}} \quad & r_1 \lambda_1 - \frac{h_1 \lambda_1}{1 - \lambda_1} + r_2 \lambda_2 - \frac{h_2 \lambda_2}{(1 - \lambda_1)(1 - \lambda_1 - \lambda_2)} \\ \text{s.t.} \quad & \lambda_1 + \lambda_2 < 1 \\ & \lambda_1 \ge 0, \quad \lambda_2 \ge 0. \end\}\)

For our first example, we shall take \(r_1 = 16, r_2 = 9, h_1 = 4\), and \(h_2 = 1\). Figure 4.5 shows the graph of the response surface, \(\{\mathcal{U}(\lambda_1, \lambda_2), \lambda_1 \ge 0, \lambda_2 \ge 0\}\). In this case, since \(h_1 > h_2\), the \(h\)-\(\mu\) rule is in effect and Figure 4.5 confirms what we know already from Theorem 4.13): the objective function, \(\mathcal{U}(\lambda_1, \lambda_2)\), is jointly concave in \(\lambda = (\lambda_1, \lambda_2)\).

Compare this example with the \(FIFO\) example with the same parameters, presented in Section 4.6.1. As we saw there (cf. Figure 4.3), the objective function, \(\mathcal{U}(\lambda_1, \lambda_2)\), is not jointly concave in \(\lambda = (\lambda_1, \lambda_2)\), under the \(FIFO\) queue discipline.