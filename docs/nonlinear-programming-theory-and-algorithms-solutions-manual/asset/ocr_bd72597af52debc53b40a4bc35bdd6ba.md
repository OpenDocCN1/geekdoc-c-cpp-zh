Now, noting that \( f(\alpha y) = f(y) \) for any \( \alpha > 0 \), we can restrict our attention without loss of generality to \( y \) such that \( \|y\| = 1 \), and so, we need to show equivalently that

\(\min_{\|y\|=1} \left[ \frac{1}{(y^T D y)(y^T D^{-1} y)} \right] \ge \frac{4\alpha}{(1+\alpha)^2}\)

i.e., \(\max_{\|y\|=1} [(y^T D y)(y^T D^{-1} y)] \le \frac{(1+\alpha)^2}{4\alpha} .\) (1)

For any normalized vector \( y \) the expression \( y^T D y = \sum_{i=1}^n d_i y_i^2 \) is simply a convex combination of \( d_1, ..., d_n \), that is, it represents some value in the interval \( [d_1, d_n] \), where \( d_1 \) and \( d_n \) are respectively the smallest and the largest eigenvalues of \( H \). Therefore, for any fixed \( y \), there exists a unique \( \beta \in [0, 1] \) such that \( y^T D y = \beta d_1 + (1 - \beta) d_n \), where by algebra, we have that \( \beta = \sum_i y_i^2 \frac{(d_n - d_i)}{(d_n - d_1)} \).

Likewise, \( y^T D^{-1} y = \hat{\beta} (\frac{1}{d_1}) + (1 - \hat{\beta}) (\frac{1}{d_n}) \) where \( \hat{\beta} = \sum_i y_i^2 \left[ \begin{matrix} \frac{1}{d_1} - \frac{1}{d_i} \\ \frac{1}{d_1} - \frac{1}{d_n} \end{matrix} \right] = \sum_i y_i^2 \frac{(d_n - d_i)}{(d_n - d_1)} \cdot \frac{d_1}{d_i} \).

Hence, since \( d_i / d_1 \le 1, \forall i \), we have that \( \hat{\beta} \le \beta \). Consequently, since \( \frac{1}{d_1} \ge \frac{1}{d_n} \), we get that \( y^T D^{-1} y \le \beta (\frac{1}{d_1}) + (1 - \beta) (\frac{1}{d_n}) \). Thus, for the left-hand side of (1), we get

\(\min_{\|y\|=1} [(y^T D y)(y^T D^{-1} y)] \le \max_{0 \le \beta \le 1} \left[ \beta d_1 + (1 - \beta) d_n \right] \left[ \beta \left( \frac{1}{d_1} \right) + (1 - \beta) \left( \frac{1}{d_n} \right) \right]\)
\(= \max_{0 \le \beta \le 1} \left[ - \frac{(\alpha - 1)^2}{\alpha} \beta^2 + \frac{(\alpha - 1)^2}{\alpha} \beta + 1 \right].\) (2)