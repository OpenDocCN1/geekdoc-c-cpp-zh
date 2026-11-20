Therefore,

$$ \text{Pr}(X \neq Y) \ge 1 - \sum_{z \in \Omega} \min\{\mu(z), \nu(z)\} \\
= \sum_{z \in \Omega} \mu(z) - \min\{\mu(z), \nu(z)\} \\
= \sum_{\mu(z) \ge \nu(z)} \mu(z) - \nu(z) \\
= \max_{S \subset \Omega} \mu(S) - \nu(S) \\
= d_{TV}(\mu, \nu). $$

This completes the proof of part (a) of the lemma.

# Proof of Lemma, part (b):

For all \( z \in \Omega \), let

$$ \omega(z, z) = \min\{\mu(z), \nu(z)\}. $$

This ensures \( d_{TV}(\mu, \nu) = \text{Pr}(X \neq Y) \). Now we need to complete the construction of \( \omega \) in a valid way. This requires defining the off-diagonal terms in a way that guarantees \( \omega \) has the correct marginal distributions.

For \( y, z \in \Omega, y \neq z \), let

$$ \omega(y, z) = \frac{(\mu(y) - \omega(y, y))(\nu(z) - \omega(z, z))}{1 - \sum_{x \in \Omega} \omega(x, x)} $$

It is straightforward to verify that \( \omega \) satisfies (2.2) and (2.3), thus it is a valid coupling.

We will consider couplings for Markov chain. Consider a pair of Markov chains \( (X'_t) \) and \( (Y'_t) \) on \( \Omega \) with transition matrices \( P_X \) and \( P_Y \), respectively. Typically in our applications, the Markov chains are identical: \( P_X = P_Y \). The Markov chain \( (X'_t, Y'_t) \) on \( \Omega \times \Omega \) is a (Markovian) coupling if

+   For all \( a, b, c \in \Omega \), \( \text{Pr}(X'_{t+1} = c | X'_t = a, Y'_t = b) = P_X(a, c) \), and
+   
+   For all \( a, b, c \in \Omega \), \( \text{Pr}(Y'_{t+1} = c | X'_t = a, Y'_t = b) = P_Y(b, c) \).

In other words, if we simply observe the first coordinate, it behaves like \( P_X \) and similarly the second coordinate acts according to \( P_Y \). This is a more restrictive form of coupling then is necessary. In general, we might only have \( \text{Pr}(X'_{t+1} = c | X'_t = a) = P_X(a, c) \) and similarly for the second coordinate. Such a coupling is called a non-Markovian coupling, since the joint process is not itself a Markov chain on the product space. Most applications of coupling construct Markovian couplings, this simplifies the analysis.