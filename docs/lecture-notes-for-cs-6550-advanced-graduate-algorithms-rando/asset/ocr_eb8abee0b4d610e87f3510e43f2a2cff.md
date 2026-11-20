# Theorem: [Johnson, Lindenstrauss '84]

For all \(\epsilon > 0\), all \(X=\{x_1, ..., x_n\}\) where \(x_i \in \mathbb{R}^k\)

there is a (linear) map \(f: \mathbb{R}^k \to \mathbb{R}^l\) with \(l=O(\frac{\log n}{\epsilon^2})\)

where for all \(x_i, x_j \in X\),

\((1-\epsilon)\|x_i-x_j\|_2^2 \le \|f(x_i)-f(x_j)\|_2^2 \le (1+\epsilon)\|x_i-x_j\|_2^2\)

with probability \(\ge 1 - \frac{1}{\text{Poly}(n)}\)