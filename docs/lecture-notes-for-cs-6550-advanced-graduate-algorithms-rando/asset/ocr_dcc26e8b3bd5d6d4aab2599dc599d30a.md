+   3. **(Monte Carlo)** Using $\ell := \frac{3n^4}{\epsilon^2} \log(2/\delta)$ trials, estimate $FAIL_G(p)$ to within $1 \pm \epsilon$ with probability $1 - \delta$ and end program.

+   4. Calculate $\alpha = 2 - \ln(\ln(O(1))/\zeta \ln n$, where $\zeta$ satisfies $p^C = n^{-2-\zeta}$.

+   5. Using the extension of Karger's min-cut algorithm described in Section [] enumerate all cuts of size $\le \alpha C$, with probability $1 - \delta$.

+   6. Construct the DNF $\Phi$ as described in Section []

+   7. Using FPRAS of section [] evaluate $f(\Phi)$ to within a multiplicative error of $1 + \epsilon$ with probability $1 - \delta$.

+   8. Output $f(\Phi)$

This algorithm calculates $FAIL_G(p)$ to within a multiplicative error of $(1 \pm \epsilon)$ with probability $(1 - \delta)^2$. Each step takes polynomial time with respect to its input, $1/\epsilon$ and $\log(1/\delta)$. Composing all this we get an algorithm whose running time is polynomial in $|G|, |\log p|, 1/\epsilon$ and $|\log \delta|$, and the cumulative multiplicative error is bounded by $(1 \pm \epsilon)$ with error probability bounded by $1 - (1 - \delta)^2$.

# 8 Open problems

An interesting open problem is to devise a deterministic approximation algorithm for $FAIL_G(p)$. Karger [] showed that his approach can be efficiently derandomized when $FAIL_G(p) \le 1/n^4$. However it is open how to derandomize the case $FAIL_G(p) > 1/n^4$, which was the somewhat trivial case for the randomized algorithm. The high-level idea for the deterministic algorithm for small failure probabilities is the following. There is an efficient deterministic algorithm to list all small cuts via max-flow computations. Then $FAIL_G(p)$ can be estimated via inclusion-exclusion where only the first few terms are needed for a sufficient estimate.

# References

+   [1] D. R. Karger. Global min-cuts in RNC, and other ramifications of a simple min-cut algorithm. In Proceedings of the Fourth Annual ACM-SIAM Symposium on Discrete Algorithms (Austin, TX, 1993), pages 21–30, New York, 1993. ACM.

+   [2] D. R. Karger. A randomized fully polynomial time approximation scheme for the all-terminal network reliability problem. SIAM J. Comput., 29(2):492-514, 1999.

+   [3] D. R. Karger. A randomized fully polynomial time approximation scheme for the all-terminal network reliability problem. SIAM Rev., 43(3):499-522, 2001. Reprint of SIAM J. Comput. 29 (1999), no. 2, 492-514.

+   [4] R. M. Karp and M. Luby. Monte Carlo algorithms for the planar multiterminal network reliability problem. J. Complexity, 1(1):45-64, 1985.

+   [5] R. M. Karp, M. Luby, and N. Madras. Monte Carlo approximation algorithms for enumeration problems. J. Algorithms, 10(3):429-448, 1989.