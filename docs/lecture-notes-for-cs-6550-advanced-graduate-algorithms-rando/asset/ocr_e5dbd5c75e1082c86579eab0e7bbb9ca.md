Alg.: Choose $t$ random elements from $S$.
Let $R=\{r_1, ..., r_t\}$
Return $\text{median}(R)$.

Claim: if $t \ge \frac{2}{\epsilon^2} \log(\frac{2}{\delta})$ then the alg. returns an
$\epsilon$-approx. median with prob. $\ge 1-\delta$.
This is an $(\epsilon, \delta)$-approximation of the median.

Proof: Let $S_L = \{x \in S: \text{rank}(x) \le \frac{m}{2} - \epsilon m\}$
$S_M = \{x \in S: \frac{m}{2} - \epsilon m \le \text{rank}(x) < \frac{m}{2} + \epsilon m\}$
$S_U = \{x \in S: \text{rank}(x) \ge \frac{m}{2} + \epsilon m\}$
If $< \frac{1}{2}$ elements of $S_L$ \& $< \frac{1}{2}$ of $S_U$
are in $R$ then the median of $R$ is in $S_M$
and it's an $\epsilon$-approx median.