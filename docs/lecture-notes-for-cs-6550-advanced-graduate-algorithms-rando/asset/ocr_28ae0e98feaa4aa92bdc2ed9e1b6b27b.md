# Example: Frequency moments

For integer \( k \ge 1 \), let \( F_k = \sum_{i=1}^n f_i^k \)

So \( g(r) = r^{-k} \)

Run AMS alg. & we have \( X = m(r^{-k} - (r-1)^k) \)

We know: \( E[X] = F_k \)

Idea: Do indep't trials to get \( X_1, ..., X_t \) & output \( \frac{1}{t} \sum_{i=1}^t X_i \)

Hope to use Chernoff to show it's \( (\epsilon, \delta) \)-approx.

But: \( X_i \) can be huge.

So show \( Var(X) \) is small & apply Chebyshev's.

Lemma: \( Var(X) \le k n^{1 - 2/k} F_k^2 \)

For \( \delta = \frac{3 Var(X)}{\epsilon^2 E[X]^2} = \frac{3 k n^{1 - 2/k} F_k^2}{\epsilon^2 F_k^2} = 3 k n^{1 - 2/k} \epsilon^{-2} \)

let \( Y = \frac{1}{t} \sum_{i=1}^t X_i \): mean of \( t \) trials.