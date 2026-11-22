![](bbox=[0.15, 0.08, 0.85, 0.38])

Figure 2.14 U(\lambda) for Three-Class Example

U(\lambda) = U(\nu_2) + r_1(\lambda - \nu_2), \nu_2 \le \lambda \le \nu_1
U(\lambda) = U(\nu_1) = \sum_{i=1}^m r_i(\nu_i - \nu_{i+1}), \nu_1 \le \lambda.

Figure 2.14 illustrates the graph of $U$. Between breakpoints, $\nu_{i+1}$ and $\nu_i$, one can increase $\lambda$ by admitting customers with reward $r_i$ (class-$i$ customers). Customers of class $i$ are arriving at rate $\Lambda_i = \nu_i - \nu_{i+1}$ (with $\nu_{m+1} = 0$). When the supply of such customers is exhausted (that is, when $\lambda$ reaches the breakpoint $\nu_r = \Lambda_m + \dots + \Lambda_r$), in order to increase $\lambda$ further one must admit customers with the next lower reward, $r_{i-1}$ (class-$(i-1)$ customers).

As the graph in Figure 2.14 clearly shows, the utility function $U$ corresponds to a situation in which the marginal utility of the arrival rate $\lambda$ is piecewise constant. The corresponding marginal utility function, $U'(\lambda)$, is given by

U'(\lambda) = r_m, 0 \le \lambda < \nu_m
U'(\lambda) = r_{m-1}, \nu_m \le \lambda < \nu_{m-1}
\(\vdots\)
U'(\lambda) = r_1, \nu_2 \le \lambda < \nu_1
U'(\lambda) = 0, \nu_1 \le \lambda.

The graph of $U'(\lambda)$ is illustrated in Figure 2.15.

It follows from the analysis in Section 2.3 that $U''(\lambda) = \tilde{F}^{-1}(\lambda/\Lambda)$, where the system under study is a $GI/GI/1$ queue with a discrete reward distribution,