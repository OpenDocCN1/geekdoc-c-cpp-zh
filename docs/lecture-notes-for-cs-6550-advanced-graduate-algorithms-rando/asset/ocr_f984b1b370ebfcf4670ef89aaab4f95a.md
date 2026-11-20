Fix a cut \(\mathcal{S}\) of size \(\le \alpha C\). For the above algorithm to output \(\mathcal{S}\), it must not choose any edge in \(\mathcal{S}\) during step 1, and in step 3, the random subset \(T\) should correspond to one side of the cut defined by \(\mathcal{S}\). Since every vertex (of every intermediate graph) has degree \(\ge C\) (since \(C = \text{MINCUT}(G)\)),

\(\text{Pr}(\mathcal{S} \text{ survives till step } 3) \ge \prod_{t=0}^{n-t-1} \left( 1 - \frac{\alpha C}{(n-t)C/2} \right)\)
\(= \frac{\binom{n-2\alpha}{k}}{\binom{n}{k}} \quad (2)\)
\(\ge \frac{1}{\binom{n}{k}} \quad (3)\)

Hence,

\(\text{Pr}(\text{output} = \mathcal{S}) \ge \frac{1}{\binom{n}{k}} 2^{-k+1}\)
\(\ge 2 \left( \frac{k}{2en} \right)^k\)
\(\ge n^{-2\alpha} \text{ (assuming } \alpha > 2 \text{)}\)
\(= n^{-[2\alpha]}\)

Since \(\mathcal{S}\) was an arbitrary cut of size \(\le \alpha C\), we have that the number of cuts of size \(\le \alpha C\) is \(\le n^{[2\alpha]}\). This bound can be improved to \(n^{-2\alpha}\) if we replace the right hand side of equation (2) with \(\binom{k_0}{k} / \binom{n}{k}\), whose definition would involve \(\Gamma\) functions.

In order to enumerate all "small cuts" with high probability, we repeat the above algorithm \(r := \theta \log(\theta/\delta)\) times, where \(\theta = n^{[2\alpha]}\). For a specific cut \(\mathcal{S}\), \(\text{Pr}(\mathcal{S} \text{ was not the result of the 'trial'}) \le 1 - 1/\theta\). Hence the probability that \(\mathcal{S}\) was not the result any of the r-trials is bounded above by \((1 - 1/\theta)^\theta\). This implies that the probability that some "small cut" did not appear in any of the r-trials, is bounded above by \(\theta(1 - \theta^{-1})^{\theta \log(\theta/\delta)} \le \delta\).

This gives us an algorithm which for any \(\alpha > 1, \delta > 0\), enumerates all cuts of a graph of size \(\le \alpha C\) with probability \(1 - \delta\) and running time \(O(rn^2)\).

# ## 5 A FPRAS for #DNF

In this section, we consider the problem of estimating the number of satisfying assignments of a DNF formula, and its weighted version.

Let \(\Phi\) be a DNF formula with \(M\) clauses \(\theta_1, \dots, \theta_M\). Let \(r_i\) be the number of literals appearing in \(\theta_i\). Let \(N\) denote the total number of distinct variables in \(\Phi\). Without loss of generality assume \(\Phi\) is satisfiable (checking this can be done in time \(O(\sum r_i)\)). Let \(0 \le p \le 1\), be given. Consider a random assignment with bias \(p\). We wish to calculate the probability, \(f(\Phi)\), of the random assignment satisfying \(\Phi\). In case \(p = 1/2\), it reduces to the problem of counting the number of satisfying assignments.

The obvious trick of choosing a random assignment (with required bias) and checking if it satisfies \(\Phi\) is out of question, since \(f(\Phi)\) can be exponentially small. Let \(w_i\) denote the probability that a random assignment satisfies the \(i\)'th clause. If \(p_i\) and \(n_i\) denote the number of positive and negative literals appearing in \(\theta_i\), then \(w_i = p^{p_i}(1-p)^{n_i}\). Finally, put \(Z = \sum_i w_i\). Consider the following algorithm: