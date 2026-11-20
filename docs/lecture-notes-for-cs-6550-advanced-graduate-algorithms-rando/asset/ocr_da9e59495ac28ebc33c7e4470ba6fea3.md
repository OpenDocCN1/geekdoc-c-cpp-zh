By the mean value theorem (from basic calculus), for all $x \ge 1$, there exists $\xi(x) \in [x-1, x]$ such that

$x^k - (x-1)^k = k\xi^{k-1} \le kx^{k-1},$

where the last step uses $k \ge 1$. Using this bound in (6.2), we get

\(\text{Var}X \le m \sum_{j=1}^n \sum_{i=1}^{f_j} ki^{k-1} \left( k - (i-1)^k \right)\)
\(\le m \sum_{j=1}^n k f_j^{k-1} \sum_{i=1}^{f_j} \left( k - (i-1)^k \right)\)
\(= m \sum_{j=1}^n k f_j^{k-1} f_j\)
\(= k F_k F_{2k-1} .\)

For reasons we shall soon see, it will be convenient to bound Var X by a multiple of $(\mathbb{E}X)^2$, i.e., $F_k^2$. To do so, we shall use the following lemma.

**Lemma 6.3.1.** Let $n > 0$ be an integer and let $x_1, ..., x_n \ge 0$ and $k \ge 1$ be reals. Then

\((\sum x_i) \left( \sum x_i^{2k-1} \right) \le n^{1-1/k} \left( \sum x_i^k \right)^2 ,\)

where all the summations range over $i \in [n]$.

Proof. We continue to use the convention that summations range over $i \in [n]$. Let $x_k = \max_{i \in [n]} x_i$. Then, we have

$x_k^{k-1} = (x_k^k)^{(k-1)/k} \le \left( \sum x_i^k \right)^{(k-1)/k} .$ (6.4)

Since $k \ge 1$, by the power mean inequality (or directly, by the convexity of the function $x \mapsto x^k$), we have

\(\frac{1}{n} \sum x_i \le \left( \frac{1}{n} \sum x_i^k \right)^{1/k} .\) (6.5)

Using (6.4) and (6.5) in the second and third steps (respectively) below, we compute

\((\sum x_i) \left( \sum x_i^{2k-1} \right) \le (\sum x_i) \left( x_k^{k-1} \sum x_i \right)\)
\(\le (\sum x_i) \left( \sum x_i^k \right)^{(k-1)/k} \left( \sum x_i^k \right)\)
\(\le n^{1-1/k} \left( \sum x_i^k \right)^{1/k} \left( \sum x_i^k \right)^{(k-1)/k} \left( \sum x_i^k \right)\)
\(= n^{1-1/k} \left( \sum x_i^k \right)^2 ,\)

which completes the proof.

Using the above lemma in (6.3), with $x_j = f_j$, we get

\(\text{Var}X \le k F_k F_{2k-1} \le kn^{1-1/k} F_k^2 .\) (6.6)