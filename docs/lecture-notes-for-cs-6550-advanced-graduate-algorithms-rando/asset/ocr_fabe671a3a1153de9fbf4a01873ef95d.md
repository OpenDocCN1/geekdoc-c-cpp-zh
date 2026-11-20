Since \ln(8/\delta^2) \le 3\ln(2/\delta) (because \delta \le 1), the condition is met if

k + 1 \le \frac{\sigma^2}{18\Delta \ln(2/\delta)},

which holds since k + 1 \le K. Thus the paths with heads in H_{k+1} have projection at least \frac{1}{4}(k+1)\sigma + \frac{3}{4}\sigma with probability at least \delta^2/8.

For the fourth and final step of the induction, we apply Lemma 15.26 to increase the overall probability of the paths while decreasing their projection somewhat. To achieve a probability of 1 - \delta/2, we need to set \beta = \delta^2/8 and \lambda = \sqrt{2\ln(2/\delta)} so that 1 - e^{-\lambda^2/2} = 1 - \delta/2. Then we set

\gamma = \sqrt{2\ln(1/\beta)} + \lambda = \sqrt{2\ln(8/\delta^2)} + \sqrt{2\ln(2/\delta)} \le \sqrt{2\ln(2/\delta)}(\sqrt{3} + 1) \le 3\sqrt{2\ln(2/\delta)}.

This reduces the projection of the paths by at most \frac{3}{4}\sigma when \gamma\sqrt{4(k+1)\Delta} \le \frac{3}{4}\sigma, or when

k + 1 \le \frac{9\sigma^2}{64\gamma^2\Delta}.

This inequality holds if

k + 1 \le \frac{\sigma^2}{128\Delta \ln(2/\delta)}.

This condition holds since k + 1 \le K. Thus the paths have projection at least (k+1)\sigma/4 with probability at least 1 - \delta/2.

The proof of the main theorem, Theorem 15.20, now follows from this theorem by a similar argument as used in the proof of Theorem 15.28.

Theorem 15.20: If L and R are \alpha-large, then with constant probability, L' and R' are \frac{\alpha}{2}-large and are \Delta-separated for \Delta = C/\sqrt{\log n} for an appropriate choice of constant C.

Proof. If L and R are \alpha-large, but with constant probability q > 0, L' and R' are not \frac{\alpha}{2}-large for \Delta, then by Lemma 15.25 we can define the matching graph, and by Theorem 15.27, we can find paths of length at most 4K having projection \sigma K/4 with probability at least 1 - \delta/2. Let i, j be the head and tail of such a path (respectively); since the path has length at most 4K, we know that d(i,j) \le 4K\Delta, so that \|v_i - v_j\|^2 \le 4K\Delta. By Lemma 15.23, we know that

\text{Pr}[(v_i - v_j) \cdot r \ge K\sigma/4] \le e^{-K\sigma^2/32\|v_i - v_j\|^2} \le e^{-K\sigma^2/128\Delta}.

By the definition of K in Theorem 15.31, K/\Delta = \Theta(\Delta^{-2}) = \Theta(C^{-2}\log n), so that the probability is at most

e^{-\Theta(C^{-2}\log n)} = n^{-\Theta(C^{-2})}.

Thus if we set C to an appropriate constant, we have that the probability is at most n^{-c}, and over all possible i,j pairs this probability is at most n^{-c+2}. For n sufficiently large this contradicts the fact that such paths exist with probability at least 1 - \delta/2.

We still have a few remaining lemmas to prove. To prove Lemma 15.26 requires a theorem whose proof is beyond the scope of this book; in order to state the theorem we need a few definitions. Given a set A \subseteq \Re^n, we let \mu(A) denote the probability that a random vector r \in A. For \gamma > 0, we let A_\gamma = \{r' \in \Re^n : \exists r \in A, \|r - r'\| \le \gamma\}. Recall that \Phi(x) is the cumulative distribution function of the standard normal probability distribution, and that