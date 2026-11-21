
### Theorem B.2
Let $X \sim \text{Geom}(p)$. Then

$$
E[X] = \frac{1}{p} \quad \text{Var}[X] = \frac{1}{p^2}.
$$ (B.8)

## B.4 THE NEGATIVE BINOMIAL DISTRIBUTION

Toss a fair six-sided die until the 8th appearance of “2”. What is the probability that this will occur on the 30th toss? More generally, consider a sequence of independent Bernoulli trials with each trial having success probability p. What is the probability that the rth success will occur on the xth trial? Let X denote the trial at which the rth success occurs. Then X has a negative binomial distribution with parameters r and p, and its probability mass function is

$$
P(X=x) = \binom{x-1}{r-1} p^r (1-p)^{x-r}, \quad x=r, r+1, r+2, \dots.
$$ (B.9)

If the rth success occurs on the xth trial, then there must be (r - 1) successes in the first (x - 1) trials. There are $\binom{x-1}{r-1}$ ways to choose the trials where the success occurs; in addition, the probability of r successes and (x - r) failures is $p^r (1-p)^{x-r}$.

### Example B.6
The probability that in tossing a fair six-sided die, the 8th appearance of “2” occurs on the 30th toss is $P(X=30) = \binom{30-1}{8-1}(1/6)^8(5/6)^{22} = 0.0168$. $\square$

We check that Equation B.9 is indeed a probability mass function:

$$
\begin{aligned}
\sum_{x=r}^{\infty} \binom{x-1}{r-1} p^r (1-p)^{x-r} &= \sum_{y=0}^{\infty} \binom{y+r-1}{r-1} p^r (1-p)^y \quad \text{set } y=x-r \\
&= \frac{p^r}{(1-(1-p))^r} \\
&= 1,
\end{aligned}
$$

where we use the identity

$$
\frac{1}{(1-w)^n} = \sum_{k=0}^{\infty} \binom{k+m-1}{m-1} w^k.
$$

### Theorem B.3
Let $X$ be a negative binomial random variable with parameters $r$ and $p$. Then

$$
E[X] = \frac{r}{p} \qquad \text{Var}[X] = \frac{r(1-p)}{p^2}
$$ (B.10)

Proof Let $X_1$ denote the geometric random variable giving the number of trials until the first success, $X_2$ the geometric random variable giving the number of additional trials after the first success until the second success... \( X_r \) the number of additional trials after the \( (r-1) \)st success until the \( r \)th success. Then \( X = \sum_{j=1}^r X_j \) and since \( X_i, i = 1, 2, ..., r \), are independent, we have

$$
\begin{aligned}
E[X] &= \sum_{i=1}^r E[X_i] = \sum_{i=1}^r \frac{1}{p} = \frac{r}{p} \\
Var[X] &= \sum_{i=1}^r Var[X_i] = \sum_{i=1}^r \frac{1-p}{p^2} = \frac{r(1-p)}{p^2}.
\end{aligned}
$$

## B.5 THE HYPERGEOMETRIC DISTRIBUTION

Suppose there are \( M \) women and \( N \) men at a college. You form a committee of size \( n, n \le \min(M, N) \). There are \( \binom{M+N}{n} \) ways to choose a committee, of which \( \binom{M}{x} \binom{N}{n-x} \) have \( x \) women and \( (n-x) \) men. Suppose the committee is chosen randomly, and let \( X \) denote the number of women on the committee. Then \( X \) is called a hypergeometric random variable, with pmf

$$
f(x) = P(X = x) = \frac{\binom{M}{x} \binom{N}{n-x}}{\binom{M+N}{n}}, \quad x = 0, 1, 2, ..., n; x \le \min(M, N); x \ge n - M.
$$ (B.11)

It is helpful to visualize this using Table B.1. None of the four cells in the table \( (n, n-x, M-x, N-n+x) \) may be negative, leading to four constraints on the range of \( x \). For example, if the committee is of size \( n = 300 \) and there are only \( N = 250 \) men at the college, there must be at least \( n - N = 50 \) women on the committee.

Since each committee of size \( n \) can have either \( 0, 1, 2, ..., \) or \( n \) women serving on it, \( \sum_{x=0}^n \binom{M}{x} \binom{N}{n-x} = \binom{M+N}{n} \), the total number of committees of size \( n \) from \( M+N \) people. Thus \( \sum_{x=0}^n f(x) = 1 \).

### Theorem B.4
For a hypergeometric variable \( X \) with parameters \( M, N \), and \( n \),

$$
E[X] = \frac{nM}{M+N} \qquad Var[X] = \frac{nMN(M+N-n)}{(M+N)^2(M+N-1)}
$$

Proof In a college of \( M \) women and \( N \) men, select a committee of size \( n, n \le \min(M, N) \). Let \( X_j = 1 \) if the \( j \)th person chosen is a woman, and \( X_i = 0 \) otherwise,

### TABLE B.1 Table for Hypergeometric Distribution

| | Women | Men | Total |
|---|---|---|---|
| On committee | \( x \) | \( n - x \) | \( n \) |
| Off committee | \( M - x \) | \( N - n + x \) | \( M + N - n \) |
| Total | \( M \) | \( N \) | \( M + N \) |

\( i = 1, 2, \dots, n \). Then $P(X_i = 1) = M/(M + N)$, so $E[X_i] = 1 \times P(X_i = 1) + 0 \cdot P(X_i = 0) = M/(M + N)$. Thus, $X = \sum_{i=1}^n X_i$ gives the number of women on the committee and

$$
E[X] = \sum_{i=1}^n E[X_i] = \sum_{i=1}^n \frac{M}{M + N} = \frac{nM}{M + N}.
$$

Now, from Corollary 9.2 and since, by symmetry, $\text{Cov}[X_i, X_j] = \text{Cov}[X_1, X_2]$, we have

$$
\begin{aligned}
\text{Var}[X] &= \sum_{i=1}^n \text{Var}[X_i] + 2 \sum_I \sum_J \text{Cov}[X_i, X_j] \tag{B.12} \\
&= \frac{nNM}{(M + N)^2} + n(n - 1)\text{Cov}[X_1, X_2] \tag{B.13}
\end{aligned}
$$

Now, consider the case that $n = M + N$. Then $X = M$ since *all* the women at the college must be selected. In this case, $\text{Var}[X] = 0$. Thus, from Equation B.13, we have

$$
\text{Cov}[X_1, X_2] = - \frac{MN}{(M + N)^2(M + N - 1)}.
$$

Thus, in the general case ($n$ not necessarily equal to $M + N$), Equation B.13 gives

$$
\text{Var}[X] = \frac{nMN}{(M + N)^2} \cdot \frac{M + N - n}{M + N - 1}.
$$

which establishes the result.

## B.6 THE POISSON DISTRIBUTION

### Definition B.1
The discrete random variable $X$ with range $0, 1, 2, \dots$ has a Poisson distribution with parameter $\lambda > 0$ if its pmf is

$$
f(x) = P(X = x) = \frac{\lambda^x e^{-\lambda}}{x!}, \quad x = 0, 1, 2, \dots.
$$ (B.14)

We see that Equation B.14 is a probability mass function since

$$
\sum_{x=0}^\infty \frac{\lambda^x e^{-\lambda}}{x!} = e^{-\lambda} \sum_{x=0}^\infty \frac{\lambda^x}{x!} = e^\lambda e^{-\lambda} = 1.
$$

The Poisson distribution is often used to model counts.

### Example B.7
Suppose the number of typographical errors on a web page for a certain company follows a Poisson random variable with \(\lambda = 1.5\). Find the probability that there are at most two typographical errors on a given page.

**Solution** Let \(X\) denote the number of typographical errors on a web page. Then the probabilities are given by \(f(x) = 1.5^x e^{-1.5}/x!, x = 0, 1, 2, ..., so F(2) = e^{-1.5}(1 + 1.5 + 1.5^2/2!) \approx 0.8088.\)

We leave as an exercise the proof of the following.

### Theorem B.5
Let \(X\) be a Poisson random variable with \(\lambda > 0\). Then,

$$
E[X] = \lambda \quad \text{Var}[X] = \lambda.
$$

The following theorem allows us to work with sums of Poisson random variables.

### Theorem B.6
Let \(X_1, X_2, ..., X_n\) be independent Poisson random variables with parameters \(\lambda_1, \lambda_2, ..., \lambda_n\), respectively. Then \(X = X_1 + X_2 + ... + X_n\) is Poisson with parameters \(\lambda_1 + \lambda_2 + ... + \lambda_n\).

**Proof** We will prove the result for \(n = 2\).

$$
\begin{aligned}
P(X_1 + X_2 = m) &= \sum_{j=0}^m P(X_1 = j, X_2 = m - j) \\
&= \sum_{j=0}^m P(X_1 = j) P(X_2 = m - j) \\
&= \sum_{j=0}^m \frac{\lambda_1^j e^{-\lambda_1}}{j!} \frac{\lambda_2^{m-j} e^{-\lambda_2}}{(m - j)!} \\
&= e^{-(\lambda_1 + \lambda_2)} \sum_{j=0}^m \frac{m!}{j!(m - j)!} \frac{\lambda_1^j \lambda_2^{m-j}}{m!} \\
&= \frac{e^{-(\lambda_1 + \lambda_2)}}{m!} \sum_{j=0}^m \frac{m!}{j!(m - j)!} \lambda_1^j \lambda_2^{m-j} \\
&= \frac{e^{-(\lambda_1 + \lambda_2)}}{m!} (\lambda_1 + \lambda_2)^m,
\end{aligned}
$$

where the last equality is from the binomial theorem. Thus, \(X_1 + X_2\) is Poisson with parameter \(\lambda_1 + \lambda_2\).

A proof by induction can be used to extend to a sum of \(n\) Poisson random variables.

## B.7 THE UNIFORM DISTRIBUTION

### Definition B.2
A random variable X has a uniform distribution on the interval [a, b] (for a < b) if its pdf is

$$
f(x) = \begin{cases} \frac{1}{b-a}, & a \le x \le b, \\ 0, & \text{otherwise} . \end{cases} \quad \text{(B.16)}
$$

We denote this by X ~ Unif[a, b].

We can also define the uniform distribution over the intervals (a, b), (a, b], and [a, b) by making the appropriate adjustment in the pdf.

### Theorem B.7
Let X ~ Unif[a, b]. Then

$$
E[X] = \frac{a+b}{2}, \quad \text{Var}[X] = \frac{(b-a)^2}{12}. \quad \text{(B.17)}
$$

### Proposition B.1
Let X ~ Unif[0, \theta]. Then X/\theta ~ Unif[0, 1].

**Proof** Exercise.

## B.8 THE EXPONENTIAL DISTRIBUTION

### Definition B.3
A random variable X has the exponential distribution with parameter \lambda > 0 if its pdf is

$$
f(x) = \lambda e^{-\lambda x}, \quad x \ge 0. \quad \text{(B.18)}
$$

We will write X ~ Exp(\lambda).

Another common parameterization is

$$
f(x) = \frac{1}{\rho} e^{-x/\rho}, \quad x \ge 0, \quad \text{(B.19)}
$$

with \rho = 1/\lambda > 0. Here, \rho is a scale parameter—doubling it corresponds to doubling all values—and is equal to the mean of the distribution.

### Theorem B.8
Let X have an exponential distribution with \lambda > 0. Then

$$
E[X] = \frac{1}{\lambda} = \rho. \quad \text{Var}[X] = \frac{1}{\lambda^2} = \rho^2. \quad \text{(B.20)}
$$

The exponential distribution is used to model waiting times: that is, time between the occurrence of successive events, such as the time between groups of customers
