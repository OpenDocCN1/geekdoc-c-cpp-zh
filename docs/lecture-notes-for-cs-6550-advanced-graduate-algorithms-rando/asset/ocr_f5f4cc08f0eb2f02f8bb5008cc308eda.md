Recall that when deriving Karger's algorithm, the probability of finding a single min cut was \(\frac{1}{n^2}\) which in turn implied there were less than \(n^2\) min cuts in any given graph \(G\). Similarly, if we consider the number of cuts of size \(\alpha c\) where \(\alpha \ge 1\), then

\(\text{Pr (cut of size at most } \alpha c \text{ is found)} < \frac{1}{n^{2\alpha}}\)

since we can just run Karger's algorithm down to \(2\alpha\) vertices. Therefore, the number of cuts of size at most \(\alpha c\) is \(n^{2\alpha}\).

Intuitively, when calculating the probability \(H\) is disconnected, the size of "large" cuts do not matter. If we let \(\alpha = 2 + \ln(\frac{2}{\epsilon})\), then we say that cuts with size greater than \(\alpha c\) do not matter (theorem 2.9 and 2.10 [Karger]). We enumerate all cuts with size less than or equal to \(\alpha c\) and we say \(H\) is disconnected if at least one of these cuts we satisfy.

At this point, we apply #DNF. We construct a DNF formula \(f\) where the edges are the variables \(x_i\), and the cuts are the clauses. Then,

\(x_i = \begin{cases} 1 & \text{with probability } p \\ 0 & \text{with probability } 1 - p \end{cases}\)

which would mean

\(\text{Pr (} f \text{ is satisfied)} \le FAIL_G(p)\)

(the value is within \(\frac{\epsilon}{2}\) of \(FAIL_G(p)\)). Note that the probability that \(f\) is satisfied is

\(\sum_{\sigma: \sigma \text{ is a sat. assign}} p^{pos(\sigma)}(1-p)^{neg(\sigma)}\)

where \(pos(\sigma)\) and \(neg(\sigma)\) indicate the number of clauses in \(f\) which are satisfied and the number of clauses in \(f\) which are not, respectively. This can be calculated using a variant of the #DNF scheme in the previous section. Since our #DNF scheme runs in polynomial time, this clever scheme also runs in polynomial time.

In summary, our FPRAS for estimating \(FAIL_G(p)\) is as follows: find \(c\), the size of the minimum cut of \(G\). If \(p^c > n^{-4}\), then run the experiment \(O(\frac{1}{\epsilon^2} \log \frac{1}{\delta})\) times and calculate the proportion of times in which the resulting sub-graph \(H\) is disconnected. Else, use Karger's algorithm to enumerate all cuts of size at most \(\alpha c\) and construct a corresponding DNF formula. The probability the DNF formula is satisfied is a polynomial time close estimate for \(FAIL_G(p)\) according to section 19.1.

# ## References

+   [1] D. R. Karger. A randomized fully polynomial time approximation scheme for the all-terminal network reliability problem. SIAM J. Comput., 29(2):492514, 1999.