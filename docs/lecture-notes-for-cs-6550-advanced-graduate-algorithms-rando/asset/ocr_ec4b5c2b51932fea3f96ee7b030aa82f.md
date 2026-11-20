= \frac{n-2}{n} \times \frac{n-3}{n-1} \times \cdots \times \frac{2}{4} \times \frac{1}{3}
= \frac{2}{(n)(n-1)}
= \frac{1}{\binom{n}{2}}.

In order to boost the probability of success, we simply run the algorithm \(\ell \binom{n}{2}\) times. The probability that at least one run succeeds is at least

\(1 - \left( 1 - \frac{1}{\binom{n}{2}} \right)^{\ell \binom{n}{2}} \ge 1 - e^{-\ell}.\)

Setting \(\ell = c \ln n\) we have error probability \(\le 1/n^c\).

It's easy to implement Karger's algorithm so that one run takes \(O(n^2)\) time. Therefore, we have \(O(n^4 \log n)\) time randomized algorithm with error probability \(1/\text{poly}(n)\).

A faster version of this algorithm was devised by Karger and Stein [4]. The key idea comes from looking at the telescoping product. In the initial contractions it's very unlikely we contracted an edge in the minimum cut. Towards the end of the algorithm, our probability of contracting an edge in the minimum cut grows.

From the earlier analysis we have the following. For a fixed minimum cut \(\delta(S)\), the probability that this cut survives down to \(\ell\) vertices is at least \(\binom{\ell}{2} / \binom{n}{2}\). Thus, for \(\ell = n/\sqrt{2}\) we have probability \(\ge 1/2\) of succeeding. Hence, in expectation two trails should suffice.

Improved algorithm: From a multigraph G, if G has at least 6 vertices, repeat twice:

+   1. run the original algorithm down to \(n/\sqrt{2} + 1\) vertices.

+   2. recurse on the resulting graph.

Return the minimum of the cuts found in the two recursive calls.

The choice of 6 as opposed to some other constant will only affect the running time by a constant factor.

We can easily compute the running time via the following recurrence (which is straightforward to solve, e.g., the standard Master theorem applies):

\(T(n) = 2 \left( n^2 + T(n/\sqrt{2}) \right) = O(n^2 \log n).\)

Since we succeed down to \(n/\sqrt{2}\) with probability \(\ge 1/2\), we have the following recurrence for the probability of success, denote by \(P(n)\):

\(P(n) \ge 1 - \left( 1 - \frac{1}{2} P(n/\sqrt{2} + 1) \right)^2.\)

This solves to \(P(n) = \Omega\left( \frac{1}{\log n} \right)\). Hence, similar to the earlier argument for the original algorithm, with \(O(\log^2 n)\) runs of the algorithm, the probability of success is \(\ge 1 - 1/\text{poly}(n)\).

Therefore, in \(O(n^2 \log^3 n)\) total time, we can find the minimum cut with probability \(\ge 1 - 1/\text{poly}(n)\).

Before finishing, we observe an interesting corollary of Karger's original algorithm which we will use in the next lecture to estimate the (un)reliability of a network.