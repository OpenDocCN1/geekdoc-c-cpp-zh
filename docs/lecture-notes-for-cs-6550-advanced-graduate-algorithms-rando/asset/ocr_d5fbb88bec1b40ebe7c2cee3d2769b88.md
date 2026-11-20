# 4.3 The Quality of the Estimate

The interesting part of the analysis is understanding the quality of the algorithm's estimate. Let $C_n$ denote the (random) value of $2^c$ after $n$ tokens have been processed. Notice that $\hat{n}$, the algorithm's estimate for $n$, equals $C_n - 1$. We shall prove that $\mathbb{E}[C_n] = n + 1$, which shows that $\hat{n}$ is an unbiased estimator for $n$. This by itself is not enough: we would like to prove a concentration result stating that $\hat{n}$ is unlikely to be too far from $n$. Let's see how well we can do.

To aid the analysis, it will help to rewrite Algorithm 5 in the numerically equivalent (though space-inefficient) way shown below.

```
Algorithm 6 Thought-experiment algorithm for analysis of Morris counter
Initialize:
1: c <- 1
Process (token) :
2: with probability 1/c do c <- 2c
Output: c - 1
```

Clearly, the variable $c$ in this version of the algorithm is just $2^c$ in Algorithm 5, so $C_n$ equals $c$ after $n$ tokens. Here is the key lemma in the analysis.

**Lemma 4.3.1.** For all $n \ge 0$, $\mathbb{E}[C_n] = n + 1$ and $\text{Var } C_n = n(n-1)/2$.

Proof. Let $Z_i$ be an indicator random variable for the event that $c$ is increased in line 2 upon processing the $(i+1)$th token. Then, $Z_i \sim \text{Bern}(1/C_i)$ and $C_{i+1} = (1 + Z_i)C_i$. Using the law of total expectation and the simple formula for expectation of a Bernoulli random variable,

\[
\mathbb{E}[C_{i+1}] = \mathbb{E}[\mathbb{E}[(1 + Z_i)C_i \mid C_i]] = \mathbb{E}\left[\left(1 + \frac{1}{C_i}\right) C_i\right] = C_i + 1 \mathbb{E}[C_i].
\]

Since $\mathbb{E}[C_0] = 1$, this gives us $\mathbb{E}[C_n] = n + 1$ for all $n$. Similarly,

\[
\begin{aligned}
\mathbb{E}[C_{i+1}^2] &= \mathbb{E}[\mathbb{E}[(1 + 2Z_i + Z_i^2)C_i^2 \mid C_i]] \\
&= \mathbb{E}[\mathbb{E}[(1 + 3Z_i)C_i^2 \mid C_i]] \quad \triangleright \text{ since } Z_i^2 = Z_i \\
&= \mathbb{E}\left[\left(1 + \frac{3}{C_i}\right) C_i^2\right] \\
&= \mathbb{E}[C_i^2] + 3(i + 1). \quad \triangleright \text{ by our above formula for } \mathbb{E}[C_i]
\end{aligned}
\]

Since $\mathbb{E}[C_0^2] = 1$, this gives us $\mathbb{E}[C_n^2] = 1 + \sum_{i=1}^n 3i = 1 + 3n(n+1)/2$. Therefore,

\[
\text{Var } C_n = \mathbb{E}[C_n^2] - (\mathbb{E}[C_n])^2 = 1 + \frac{3n(n+1)}{2} - (n+1)^2 = \frac{n(n-1)}{2},
\]

upon simplification.

Unfortunately, this variance is too large for us to directly apply the median trick introduced in Section 2.4. (Exercise: try it out! See what happens if you try to bound $\mathbb{P}[\hat{n} < n/100]$ using Chebyshev's inequality and Lemma 4.3.1). However, we can still get something good out of Algorithm 5, in two different ways.

+   - We could tune a parameter in the algorithm, leading to a lower variance at the cost of higher space complexity. This technique, specific to this algorithm, is explored further in the exercises.
+   - We could plug the algorithm into a powerful, widely-applicable template that we describe below.