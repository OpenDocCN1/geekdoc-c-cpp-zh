![](bbox=[0.26, 0.1, 0.73, 0.34])

Figure 4.4 Linear Utility Functions: \(\mathcal{U}(\lambda_1, \lambda_2) = 64\lambda_1 - 9\lambda_1/(1 - \lambda_1 - \lambda_2) + 12\lambda_2\)

system starts with class-2 traffic predominating, then it will become “trapped” in such a state: the real-time traffic will never gain a foothold, even though the system as a whole would be much “better off” (in terms of total utility) if real-time traffic predominated. A similar example with nonlinear utilities is in the next section.

# 4.6.2 Square-Root Utility Functions

> (Note: Figures for the examples in this section may be found in Section 4.9 at the end of the chapter.)

Now suppose \(U_i(\lambda_i) = r_i\lambda_i + s_i\sqrt{\lambda_i}\), where \(r_i \ge 0, s_i \ge 0, i = 1, 2\). When \(s_i > 0\), \(U_i(\lambda_i)\) is strictly concave with \(U'_i(0) = +\infty\). But even under these conditions there can be multiple local maxima and nonglobal convergence of the dynamic algorithm. In the example illustrated in Figure 4.7, once again user 2 places a lower value on its flow (\(r_2 = 15, s_2 = 0\)) than user 1 (\(r_1 = 64, s_1 = 8\)), but is insensitive to delay (\(h_2 = 0\)), whereas user 1 has a positive delay sensitivity (\(h_1 = 9\)). Just as in the previous example with linear utility functions, we see that \(\mathcal{U}(\lambda_1^*, \lambda_2^*)\) is significantly larger than \(\mathcal{U}(0, \lambda_2^*)\), but if the starting point is close to \((0, \lambda_2^*)\), the dynamic algorithm will converge to \((0, \lambda_2^*)\) rather than the global maximum, \((\lambda_1^*, \lambda_2^*)\).

Figure 4.8 provides an example in which the opposite is true: \(\mathcal{U}(0, \lambda_2^*)\) is significantly larger than \(\mathcal{U}(\lambda_1^*, 0)\). In the example illustrated in Figure 4.9 the two values are more nearly equal, but the objective function \(\mathcal{U}\) is still nonconcave, with a saddlepoint interior solution to the optimality conditions. Finally, Figure 4.10 illustrates an example in which the objective function is jointly concave, with an interior solution to the optimality conditions that is the unique global maximum.