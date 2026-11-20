as possible (by setting them equal), we want that \(\mu = \sqrt{2}/2\), and the resulting performance guarantee is \(1 + \sqrt{2} \approx 2.414\).

The idea behind ensuring that the local search algorithm runs in polynomial time is simple, but the details in analyzing that the idea works involve some calculation. To speed up the algorithm, rather than just requiring any decrease in cost, suppose that we insist that the cost decreases in each iteration by some factor \(1 - \delta\) that is strictly less than 1. If the objective function value is initially equal to \(M\), and the input data is integral (and hence so is any feasible objective function value), then if \(k\) is chosen such that \((1-\delta)^k M < 1\), we can be sure that \(k\) iterations suffice for the algorithm to terminate. Suppose that the algorithm stopped whenever the current solution was nearly locally optimal, in the sense that each possible move did not decrease the cost of the solution by a factor of \(1-\delta\). Consider the proof of Lemma 9.1; in order to derive equation (9.2), we use the fact that there are no improving moves. Now we must rely only on the fact any move does not improve the solution too much, and so we may only conclude that

\(f_i - \sum_{j:\sigma^*(j)=i} (c_{\sigma(j)j} - c_{\sigma^*(j)j}) \ge -\delta(C+F). \tag{9.10}\)

As we trace through the rest of the proof of Lemma 9.1, we add at most \(|F|\) such inequalities. Hence, if we let \(m = |F|\), we can conclude that

\(F^* - C + C^* \ge -m\delta(C+F).\)

Similarly, in the proof of Lemma 9.3, we derive the result by adding the inequalities (9.5), (9.7), and (9.6). Again, there are at most \(m\) inequalities, and if we require that a move produces a solution that is a factor of \(1-\delta\) cheaper, this would result in each right-hand side being \(-\delta(C+F)\) rather than 0. Hence, we can still derive that

\(F^* - F + 2C^* \ge -m\delta(C+F).\)

Adding these two inequalities, we obtain the inequality that

\((1-2m\delta)(C+F) \le 3C^* + 2F^* \le 3 \text{ OPT}.\)

Hence, the “bigger step” local search algorithm has a performance guarantee of \(\frac{3}{1-2m\delta}\).

We will show that if we set \(\delta = \epsilon/(4m)\), then we both have a polynomial-time algorithm, and achieve a performance guarantee of \((1+\epsilon)\). For the first, \((1-\epsilon/(4m))^{4m/\epsilon} \le 1/e\), and so \((4m \ln M)/\epsilon\) iterations suffice, where \(M\) can be \(\sum_{i \in F} f_i + \sum_{i \in F, j \in D} c_{ij}\) (by starting with the solution in which all facilities are open), and so this is a polynomial bound on the number of iterations. A straightforward calculation shows that \(\frac{1-\epsilon/2}{1-\epsilon} \le 1+\epsilon\) (provided \(\epsilon \le 1\)). Hence, we can convert the local search algorithm into a polynomial-time algorithm, losing an arbitrarily small factor in the performance guarantee, by requiring these bigger steps. And finally, it is easy to see that one could combine the rescaling idea with the big steps to yield the following theorem.

# **Theorem 9.5:** For any constant \(\rho > 1 + \sqrt{2}\), the rescaled local search algorithm using bigger steps yields a \(\rho\)-approximation algorithm for the uncapacitated facility location problem.

# ## 9.2 A local search algorithm for the _k_-median problem

In this section, we shall consider again the _k_-median problem originally considered in Section 7.7; however, we shall consider a slightly simpler variant in which we have a set of locations