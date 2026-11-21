we will show the heredity of the property. Consider \(x \in N_{k+1}(\lambda)\) and \(y \in N_k(\mu)\): \((S - \lambda \mathbb{I})^{k+1} x = 0 = (S - \mu \mathbb{I})^k y\). We have

\(\begin{aligned} f(x, (S - \mu)^k y) &= 0 = f\left(x, \left(S - \frac{1}{\lambda} \mathbb{I} + \left(\frac{1}{\lambda} - \mu\right) \mathbb{I}\right) y\right) \\ &= \sum_{j=0}^k C_k^j \left(\frac{1}{\lambda} - \mu\right)^{k-j} f\left(x, \left(S - \frac{1}{\lambda} \mathbb{I}\right)^j y\right). \end{aligned}\)

Now, by using the relation \(S^T \mathbb{I} = \mathbb{I} S^{-1}\), we show that

\(\begin{aligned} f(x, (S - \frac{1}{\lambda} \mathbb{I})^j y) &= \mathbb{J} x \cdot (S - \frac{1}{\lambda} \mathbb{I})^j y = (S^T - \frac{1}{\lambda} \mathbb{I})^j \mathbb{J} x \cdot y \\ &= \mathbb{J} ((S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x \cdot y = f((S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x, y). \end{aligned}\)

Therefore, we obtain

\(f(x, (S - \mu)^k y) = 0 = \sum_{j=0}^k C_k^j \left(\frac{1}{\lambda} - \mu\right)^{k-j} f\left(\left(S^{-1} - \frac{1}{\lambda} \mathbb{I}\right)^j x, y\right).\)

However, using lemma 1.20, \(x \in N_{k+1}(\lambda) = \tilde{N}_{k+1}(\lambda)\) implies that

\((S^{-1} - \frac{1}{\lambda} \mathbb{I})^{k+1-j} (S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x = 0.\)

Therefore, for all \(j \in \{1, ..., k\}\), we have \((S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x \in \tilde{N}_{k+1-j}(\lambda) \subset N_k(\lambda) = N_k(\lambda)\). Using the recurrence hypothesis, we obtain

\(f(x, (S - \mu)^k y) = 0 = \left(\frac{1}{\lambda} - \mu\right)^k f(x, y).\)

Since \(m \neq 1/\lambda\), we conclude that \(f(x, y) = 0\) and, more generally, that \(f(N_{k+1}(\lambda), N_k(\mu)) = 0\). With this intermediate result obtained, we can repeat the same argument in order to finally show that \(f(N_{k+1}(\lambda), N_{k+1}(\mu)) = 0\).

# COROLLARY 1.11.- If \(\pm 1\) is an eigenvalue of \(S\), then \(N(\pm 1)\) has an even dimension and the order of algebraic multiplicity of \(\pm 1\) is even.

PROOF.- Jordan's theorem makes it possible to decompose \(\mathbb{R}^{2d}\) into direct sums of generalized eigenspaces, where we distinguish the spaces \(N(\lambda)\), \(N(1/\lambda)\) for \(\lambda \neq \pm 1\) and \(N(\pm 1)\). Let us suppose that \(\pm 1\) is an eigenvalue of \(S\). Then, the restriction \(g = f|_{N(\pm 1) \times N(\pm 1)}\) defines an alternating bilinear form on \(N(\pm 1)\). Suppose that \(g\) is