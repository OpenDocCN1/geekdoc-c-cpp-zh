# ## 4.4 The Median-of-Means Improvement

As noted above, we have an estimator (\(\hat{n}\), in this case) for our quantity of interest (\(n\), in this case) that is unbiased but with variance so large that we are unable to get an \((\epsilon, \delta)\)-estimate (as in Definition 0.2.1). This situation arises often. A generic way to deal with it is to take our original algorithm (Algorithm 5, in this case) to be a basic estimator and then build from it a final estimator that runs several independent copies of the basic estimator in parallel and combines their output. The key idea is to first bring the variance down by averaging a number of independent copies of the basic estimator, and then apply the median trick.

Lemma 4.4.1. There is a universal positive constant \(c\) such that the following holds. Let random variable \(X\) be an unbiased estimator for a real quantity \(Q\). Let \(\{X_{ij}\}_{i \in [t], j \in [k]}\) be a collection of independent random variables with each \(X_{ij}\) distributed identically to \(X\), where

\(t = c \log \frac{1}{\delta}, \quad \text{and}\)

\(k = \frac{3 \text{Var } X}{\epsilon^2 (\mathbb{E} X)^2}.\)

Let \(Z = \text{median}_{i \in [t]} \left( \frac{1}{k} \sum_{j=1}^k X_{ij} \right)\). Then, we have \(\mathbb{P}[|Z - Q| \ge \epsilon Q] \le \delta\), i.e., \(Z\) is an \((\epsilon, \delta)\)-estimate for \(Q\).

Thus, if an algorithm can produce \(X\) using \(s\) bits of space, then there is an \((\epsilon, \delta)\)-estimation algorithm using

\(O \left( s \cdot \frac{\text{Var } X}{(\mathbb{E} X)^2} \cdot \frac{1}{\epsilon^2} \log \frac{1}{\delta} \right)\)

bits of space.

Proof. For each \(i \in [t]\), let \(Y_i = k^{-1} \sum_{j=1}^k X_{ij}\). Then, by linearity of expectation, we have \(\mathbb{E} Y_i = Q\). Since the variables \(X_{ij}\) are (at least) pairwise independent, we have

\(\text{Var } Y_i = \frac{1}{k^2} \sum_{j=1}^k \text{Var } X_{ij} + \frac{\text{Var } X}{k}.\)

Applying Chebyshev's inequality, we obtain

\(\mathbb{P} \{ |Y_i - Q| \ge \epsilon Q \} \le \frac{\text{Var } Y_i}{(\epsilon Q)^2} = \frac{\text{Var } X}{k \epsilon^2 (\mathbb{E} X)^2} = \frac{1}{3}.\)

Now an application of a Chernoff bound (exactly as in the median trick from Section 2.4) tells us that for an appropriate choice of c, we have \(\mathbb{P} \{ |Z - Q| \ge \epsilon Q \} \le \delta\).

Applying the above lemma to the basic estimator given by Algorithm 5 gives us the following result.

Theorem 4.4.2. For a stream of length at most m, the problem of approximately counting the number of tokens admits an \((\epsilon, \delta)\)-estimation in \(O(\log \log m \cdot \epsilon^{-2} \log \delta^{-1})\) space.

Proof. If we run the basic estimator as (according to Algorithm 5), using s bits of space, the analysis in Lemma 4.3.1 together with the median-of-means improvement (Lemma 4.4.1) gives us a final \((\epsilon, \delta)\)-estimator using \(O(s \epsilon^{-2} \log \delta^{-1})\) space.

Now suppose we tweak the basic estimator to ensure \(s = O(\log \log m)\) by aborting if the stored variable x exceeds \(2 \log m\). An abortion would imply that \(C_n \ge m^2 \ge n^2\). By Lemma 4.3.1 and Markov's inequality,

\(\mathbb{P} \{ C_n \ge n^2 \} \le \frac{\mathbb{E} C_n}{n^2} = \frac{n+1}{n^2}.\)

Then, by a simple union bound, the probability that any one of the \(O(\epsilon^{-2} \log \delta^{-1})\) parallel runs of the basic estimator aborts is at most \(o(1)\). Thus, a final estimator based on this tweaked basic estimator produces an \((\epsilon, \delta + o(1))\)-estimate within the desired space bound.