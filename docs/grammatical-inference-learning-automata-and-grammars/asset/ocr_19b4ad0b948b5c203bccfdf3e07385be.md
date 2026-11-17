+   * L = {a, aba, abba} and u = a.
+   * L = {a, aba, abba} and u = ab,
+   * L = \Sigma^* and u = a,
+   * L = \Sigma^* and u = \lambda.

3.3 Order the following strings for the orders $\le_{pref}$, $\le_{lex}$, $\le_{subseq}$ and $\le_{lex-length}$: aabab, bbabacaa, cc, acabaab, baaa.

3.4 Compute the Hamming distance (when possible) and the edit distance (with unit costs) between the three following strings: ababa, baaaba and babab.

3.5 Prove that the lexicographic order is not Noetherian, i.e. that you can construct a non-empty set with no minimal element. Alternatively, that there is a strictly decreasing infinite sequence.

3.6 Let $\Sigma = \{a, b\}$, prove that $\le_{lex-length}$ is a good ordering, i.e. that every non-empty set has a minimal element.

3.7 Prove that the induction principle holds for $\le_{lex-length}$, i.e. that given any property $P$, if we can prove $\forall y [\forall x \le_{lex-length} y P(x) \implies P(y)]$ then the property $P$ is true on every element of $\Sigma^*$.

3.8 Prove that if the cost matrix does not respect the triangular inequality, Algorithm 3.1 (page 58) may not return the correct value.

3.9 Give an example of a distance over $\Sigma^*$ for which the triangular inequality does not hold.

3.10 Prove that the Hamming distance is indeed a metric over each $\Sigma^n$.

3.11 Suppose we normalise the Hamming distance by dividing the distance by the length of $x$ (and with $d(\lambda, \lambda) = 0$). Is this still a metric?

3.12 Extend the Hamming distance to $\Sigma^*$ by first extending it to the alphabet $(\Sigma \cup \{\$\})^\infty$ as follows: given any strings $u$ and $v$ in $\Sigma^*$, complete $u$ and $v$ to the right by an infinity of symbols $\$` and ‘compute’ the Hamming distance between these two strings. Is this a metric?

3.13 Prove that the prefix distance is indeed a metric. The prefix distance between two strings is defined as
* if x = y, then d_pref(x, y) = 0,
* if x != y d_pref(x, y) = 2^{kp(x,y)},
Recall that the lcp of a set is the longest common prefix of the set.

3.14 Prove that the prefix distance is an ultra-metric, i.e. that the following conditions hold:
* $\forall x, y \in \Sigma^*, d_{pref}(x, y) \le 1$,
* $\forall x, y, z \in \Sigma^*, d_{pref}(x, z) \le \max[d_{pref}(x, y), d_{pref}(y, z)]$.

3.15 Suppose we normalise the prefix distance by dividing the distance between $x$ and $y$ by $|x| + |y|$ (and with $d(\lambda, \lambda) = 0$). Is this still a metric?

3.16 Give an example of a distance over $\Sigma^*$ which uses substrings. Is it a metric?

3.17 Consider using the edit distance normalised by dividing by the length of the smallest of the two strings: $d(x, y) = \frac{d_{edit}(x, y)}{1 + \min(|x|, |y|)}$. Is this a metric?