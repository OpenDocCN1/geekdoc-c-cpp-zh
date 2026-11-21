C in C, then f has a fixed point in C. This case is of no interest. We next distinguish two cases where either \(\bar{C} \neq \emptyset\) or not.

We first consider the situation \(\bar{C} \neq \emptyset\). Without loss of generality, we can assume that \(0 \in C\). There exists \(r, R > 0\), such that

\(B(0, r) \subset C \subset B(0, R)\)

since \(C\) is of non-empty interior and \(C\) is compact and thus bounded. We introduce the mapping (called the gauge of the convex set \(C\))

\(j : x \longmapsto \inf \left\{ t > 0, \frac{x}{t} \in C \right\}\)

# The limits

\(\frac{|x|}{R} \le j(x) \le \frac{|x|}{r}\)

are satisfied for all \(x \in \mathbb{R}^N\). The set \(C\) is characterized by

\(C = \{ x \in \mathbb{R}^N, j(x) \le 1 \}\)

Actually, if \(x \in C\) and \(t \ge 1\), then \(x/t + (1 - 1/t) \times 0 \in C\) because \(C\) is convex, \(0, x \in C\) and \(1/t \in [0, 1]\). Reciprocally, if \(j(x) \le 1\), we can find a sequence of real numbers \((\alpha_n)_{n \in \mathbb{N}^*}\) such that \(\lim_{n \to \infty} \alpha_n = j(x)\) and \(x/\alpha_n \in C\). We thus write \(x = \alpha_n \times \frac{x}{\alpha_n} + (1 - \alpha_n) \times 0\). If there exists an index \(n_0\) for which \(\alpha_{n_0} \le 1\), then this proves that \(x \in C\). If \(\alpha_n\) are always \(> 1\), then \(j(x) = 1\) and \(\lim_{n \to \infty} \frac{x}{\alpha_n} = x \in C\), since \(C\) is assumed to be closed. Let us now consider two points \(x, y \in \mathbb{R}^N\). We assume that \(x/\alpha \in C\) and \(y/\beta \in C\). Thus, for all \(0 \le \lambda \le 1\), we have \(\frac{\lambda}{\alpha} + \frac{1-\lambda}{\beta} y \in C\). In particular, this is satisfied for \(\lambda = \frac{\beta}{\alpha+\beta}\) for which \(\frac{\lambda}{\alpha} = \frac{1-\lambda}{\beta}\) and this relation becomes \(\frac{1}{\alpha+\beta}(x+y) \in C\). We thus have \(\alpha + \beta \ge j(x+y)\) for all \(\alpha \ge j(x)\) and \(\beta \ge j(y)\). We deduce from this that \(j\) is sub-additive

\(j(x + y) \le j(x) + j(y)\)

We use this with \(x + y = X, y = Y j(X) - j(Y) \le j(X - Y) \le \frac{|X-Y|}{r}\). With \(x + y = Y, x = X\) we similarly have \(j(Y) - j(X) \le j(Y - X) \le \frac{|X-Y|}{r}\). By combining these two relations, we arrive at \(|j(X) - j(Y)| \le \frac{|X-Y|}{r}\). Thus, \(j\) is continuous over \(\mathbb{R}^N\) (in fact, it is even Lipschitzian and we note that the Lipschitz