By assumption (H2), there exist \(\theta_t, 0 < \theta_t < 1\), and \(\alpha_t, 0 < \alpha_t < 1\), such that

\(G(t, x_t) - G(0, x_t) = t \partial_t G(\theta_t t, x_t),\)
\(G(t, x_0) - G(0, x_0) = t \partial_t G(\alpha_t t, x_0),\)

and by dividing by \(t > 0\),

\(\partial_t G(\theta_t t, x_t) \le \frac{\Delta g(t)}{t} \le \partial_t G(\alpha_t t, x_0). \tag{5.8}\)

(ii) Consider the lower and upper limits of the differential quotient:

\(\underline{d}g(0) = \liminf_{t \to 0} \frac{\Delta g(t)}{t}, \quad \overline{d}g(0) = \limsup_{t \to 0} \frac{\Delta g(t)}{t}.\)

There exists a sequence \(\{t_n : 0 < t_n \le \bar{t}\}, t_n \to 0\), such that

\(\lim_{n \to \infty} \frac{\Delta g(t_n)}{t_n} = \underline{d}g(0).\)

By assumption (H3), there exist \(x^0 \in X(0)\) and a subsequence \(\{t_{n_k}\}\) of \(\{t_n\}\) for which there exists \(x_{n_k} \in X(t_{n_k})\) such that \(x_{n_k} \to x^0\) in \(\mathcal{T}_X\) and

\(\liminf_{k \to \infty} \partial_t G(t, x_{n_k}) \ge \partial_t G(0, x^0).\)

So, from the first part of the estimate (5.8), we have for \(t = t_{n_k}\),

\(\partial_t G(\theta_{t_{n_k}} t_{n_k}, x_{n_k}) \le \frac{\Delta g(t_{n_k})}{t_{n_k}}\)

and

\(\partial_t G(0, x^0) \le \liminf_{k \to \infty} \partial_t G(\theta_{t_{n_k}} t_{n_k}, x_{n_k}) \le \lim_{k \to \infty} \frac{\Delta g(t_{n_k})}{t_{n_k}} = \underline{d}g(0).\)

Therefore,

\(\exists x^0 \in X(0), \quad \partial_t G(0, x^0) \le \underline{d}g(0),\)

and

\(\inf_{x \in X(0)} \partial_t G(0, x) \le \partial_t G(0, x^0) \le \underline{d}g(0). \tag{5.9}\)

From the second part of (5.8) and assumption (H4), we also obtain

\(\forall x \in X(0), \quad \partial_t G(0, x) \ge \overline{d}g(0) \implies \overline{d}g(0) \le \inf_{x \in X(0)} \partial_t G(0, x). \tag{5.10}\)

and necessarily

\(\inf_{x \in X(0)} \partial_t G(0, x) = \underline{d}g(0) = \overline{d}g(0) = \inf_{x \in X(0)} \partial_t G(0, x).\)

In particular, from (5.9) and (5.10),

\(\partial_t G(0, x^0) = \underline{d}g(0) = \inf_{x \in X(0)} \partial_t G(0, x)\)

and \(x^0\) is a minimizing point of \(\partial_t G(0, \cdot)\). \(\square\)