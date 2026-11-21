# **Theorem B.2** Let $X \sim \text{Geom}(p)$. Then

$E[X] = \frac{1}{p} \quad \text{Var}[X] = \frac{1}{p^2}.$ (B.8)

# B.4 THE NEGATIVE BINOMIAL DISTRIBUTION

Toss a fair six-sided die until the 8th appearance of “2”. What is the probability that this will occur on the 30th toss? More generally, consider a sequence of independent Bernoulli trials with each trial having success probability p. What is the probability that the rth success will occur on the xth trial? Let X denote the trial at which the rth success occurs. Then X has a negative binomial distribution with parameters r and p, and its probability mass function is

$P(X=x) = \binom{x-1}{r-1} p^r (1-p)^{x-r}, \quad x=r, r+1, r+2, \dots.$ (B.9)

If the rth success occurs on the x trial, then there must be (r - 1) successes in the first (x - 1) trials. There are $\binom{x-1}{r-1}$ ways to choose the trials where the success occurs; in addition, the probability of r successes and (x - r) failures is $p^r (1-p)^{x-r}$.

**Example B.6** The probability that in tossing a fair six-sided die, the 8th appearance of “2” occurs on the 30th toss is $P(X=30) = \binom{30-1}{8-1}(1/6)^8(5/6)^{22} = 0.0168$. $\square$

We check that Equation B.9 is indeed a probability mass function:

$$
\sum_{x=r}^{\infty} \binom{x-1}{r-1} p^r (1-p)^{x-r} = \sum_{y=0}^{\infty} \binom{y+r-1}{r-1} p^r (1-p)^y \quad \text{set } y=x-r
$$
$$
= \frac{p^r}{(1-(1-p))^r}
$$
$$
= 1,
$$

where we use the identity

$$
\frac{1}{(1-w)^n} = \sum_{k=0}^{\infty} \binom{k+m-1}{m-1} w^k.
$$

# **Theorem B.3** Let $X$ be a negative binomial random variable with parameters $r$ and $p$. Then

$E[X] = \frac{r}{p} \qquad \text{Var}[X] = \frac{r(1-p)}{p^2}$ (B.10)

Proof Let $X_1$ denote the geometric random variable giving the number of trials until the first success, $X_2$ the geometric random variable giving the number of additional