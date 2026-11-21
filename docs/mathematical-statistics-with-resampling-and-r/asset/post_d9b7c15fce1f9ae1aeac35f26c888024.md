
### Theorem A.4 If $X$ and $Y$ are independent, then $\text{Var}[X + Y] = \text{Var}[X] + \text{Var}[Y]$.

Note that Theorem A.3 is true regardless of whether or not $X$ and $Y$ are independent, but Theorem A.4 is not. Failure to properly allow for the latter point is a common error, which was a prime contributor to the global financial meltdown of 2008. Financial institutions calculated the risk of their portfolios based on variability calculations without allowing for the dependence between different assets. Variables that appear on the surface to be independent may in fact be dependent because of lurking variables, variables that affect both. For example, if $X$ and $Y$ are the amounts that two people default on their mortgages, then $X$ and $Y$ are dependent even if the people live in different states, because of economic conditions that affect both.

The combination of Theorem A.2 with Theorem A.3 or Theorem A.4 is very useful for working with two or more random variables. For example, for two variables, $\text{E}[aX + bY] = a\text{E}[X] + b\text{E}[Y]$, and for two independent variables, $\text{Var}[aX + bY] = a^2\text{Var}[X] + b^2\text{Var}[Y]$. For more variables, of central importance is the case of a mean of a set of variables.

## A.3 THE MEAN OF A SAMPLE OF RANDOM VARIABLES

### Definition A.7 Let $X_1, X_2, ..., X_n$ be identically distributed random variables with mean $\mu$ and variance $\sigma^2$. Then

```
$$\bar{X} = \frac{1}{n} \sum_{i=1}^{n} X_i \qquad \text{(A.3)}$$
```

is called the (sample) mean of the $X_1, X_2, ..., X_n$.

### Theorem A.5 Let $X_1, X_2, ..., X_n$ be identically distributed random variables with mean $\mu$ and variance $\sigma^2$. Then $\text{E}[\bar{X}] = \mu$. If, in addition, $X_1, X_2, ..., X_n$ are independent, then $\text{Var}[\bar{X}] = \sigma^2/n$.

### Proof

```
$$\text{E}[\bar{X}] = \text{E}\left[\frac{1}{n} \sum_{i=1}^{n} X_i\right]$$ $$= \frac{1}{n} \sum_{i=1}^{n} \text{E}[X_i]$$ $$= \frac{1}{n} \sum_{i=1}^{n} \mu$$ $$= \mu$$
```

and

```
$$\text{Var}[\bar{X}] = \text{Var} \left[ \frac{1}{n} \sum_{i=1}^n X_i \right]$$ $$= \frac{1}{n^2} \sum_{i=1}^n \text{Var}[X_i]$$ $$= \frac{1}{n^2} n \sigma^2$$ $$= \frac{\sigma^2}{n}.$$
```

### Example A.3 Let \(X_1, X_2, \dots, X_{20}\) be independent random variables, each normally distributed, \(N(3, 4^2)\). Then \(E[\bar{X}] = 3\) and \(Var[\bar{X}] = 4^2/20\).

Consider \(X_1, X_2, \dots, X_n\) independent Bernoulli random variables, each satisfying \(X_i = 1\) with probability \(p\). That is, \(E[X_i] = p\) and \(Var[X_i] = p(1 - p)\) for \(i = 1, 2, \dots, n\). Then \(\bar{X} = (1/n) \sum_{i=1}^n X_i\) is (number of 1's)/n = proportion of 1's (sample proportion). Then \(E[\bar{X}] = p\) and \(Var[\bar{X}] = p(1 - p)/n\). We will use the notation \(\hat{p}\) to denote the sample proportion (i.e., \(\hat{p} = \bar{X}\) in the case of Bernoulli random variables).

We summarize this:

### Corollary A.1 Let \(X_1, X_2, \dots, X_n\) be independent Bernoulli random variables with \(E[X_i] = p\) and \(Var[X_i] = p(1 - p)\) for \(i = 1, 2, \dots, n\). Then \(E[\hat{p}] = p\) and \(Var[\hat{p}] = p(1 - p)/n\).

In this book, we will work with independent random variables drawn from a common distribution.

### Definition A.8 Let \(X_1, X_2, \dots, X_n\) be independent random variables drawn from a common distribution. We say that the random variables are _independent and identically distributed_ or i.i.d. Let \(F\) and \(f\) denote the cdf and pdf, respectively, of the common distribution. Then we may also denote this by

```
\(X_1, X_2, \dots, X_n \stackrel{\text{i.i.d.}}{\sim} F \quad \text{or} \quad X_1, X_2, \dots, X_n \stackrel{\text{i.i.d.}}{\sim} f\)
```

## A.4 THE LAW OF AVERAGES

You may be familiar with the “law of averages,” the idea that in the long run the sample average (or sample proportion) gets closer and closer to the true mean (or proportion). The more rigorous version of this is the _strong law of large numbers_:

### Theorem A.6 (Strong Law of Large Numbers (SLLN)) Let $X_1, X_2, \ldots$ be independent and identically distributed random variables with $E[X_i] = \mu < \infty$. Then

```
$P \left( \lim_{N \to \infty} \frac{X_1 + X_2 + \cdots + X_N}{N} = \mu \right) = 1.$
```

The SLLN is usually proved in a typical probability course (Casella and Berger (2001); Ghahramani (2004); Ross (2009)).

The SLLN works by swamping, not compensation. If you are flipping a fair coin and got 80 heads in the first 100 flips, then over the next 100 flips, the expected number of heads is $50 - 20 = 30$. As you continue to flip more coins—say $10^6$ more—the extra 30 heads become insignificant. The remarkable thing about the SLLN is that it works even if the variance of the distribution is infinite. On the other hand, the SLLN does not say anything about how close the sample mean is to the true mean. If the variance is finite, then we can obtain such estimates using Chebyshev’s inequality, or a combination of the Central Limit Theorem (Section 4.3) and normal distributions.

### Theorem A.7 Let $X_1, X_2, \ldots, X_n$ be i.i.d. random variables with $E[X_i] = \mu$ and $Var[X_i] = \sigma^2 < \infty$. Then by Chebyshev’s inequality

```
$P(|\bar{X} - \mu| \ge \epsilon) \le \frac{\sigma^2}{n\epsilon^2}.$
```

### Proof

```
$Var[\bar{X}] = \sigma^2/n = E \left[ (\bar{X} - \mu)^2 \right] = \int (y - \mu)^2 f_{\bar{X}}(y) dy \ge \int \epsilon^2 I(|y - \mu| > \epsilon) f_{\bar{X}}(y) dy.$
```

Chebyshev’s inequality is typically quite conservative; a normal approximation is typically much more accurate.

## A.5 THE NORMAL DISTRIBUTION

The random variable $X$ has a normal distribution with parameters $\mu$ and $\sigma$ if its pdf is

```
$f(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-(x-\mu)^2/(2\sigma^2)}.$
```

We denote this by $X \sim N(\mu, \sigma^2)$.

### Theorem A.8 Let $X \sim N(\mu, \sigma^2)$. Then $E[X] = \mu$ and $Var[X] = \sigma^2$.

### Theorem A.9 Let $X \sim N(\mu, \sigma^2)$ and define $Z = (X - \mu)/\sigma$. Then $Z \sim N(0, 1)$.

Subtracting the mean and dividing by the standard deviation is called standardization (for any random variable, not just normal). For normal random variables, it is a key step in performing probability calculations.

```
$$P(X \le x) = \int_{-\infty}^x f(t) dt$$
$$= P(Z \le (x - \mu)/\sigma)$$
$$= \Phi((x - \mu)/\sigma),$$ (A.4)
```

where

```
$$\Phi(z) = P(Z \le z) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^z e^{-t^2/2} dt$$ (A.5)
```

is the cumulative distribution function for the standard normal distribution.

### Remark Recall the 68-95-99.7 rule: For a standard normal random variable $Z \sim N(0, 1)$,
$$P(-1 < Z < 1) \approx 0.68,$$
$$P(-2 < Z < 2) \approx 0.95,$$
$$P(-3 < Z < 3) \approx 0.997.$$

## A.6 SUMS OF NORMAL RANDOM VARIABLES

### Theorem A.10 Let $X$ be a normal random variable with mean $\mu_1$ and variance $\sigma_1^2$, and let $Y$ be a normal random variable with mean $\mu_2$, and variance $\sigma_2^2$. Assume that $X$ and $Y$ are independent. Then $X \pm Y$ is a normal random variable with mean $\mu_1 \pm \mu_2$ and variance $\sigma_1^2 + \sigma_2^2$.

### Example A.4 In the town of Sodor, the weights of boys are normally distributed, $N(100, 5^2)$, while the weights of girls are normally distributed, $N(90, 6^2)$. If a boy and a girl are selected independently and at random from the population, what is the probability that the boy will weigh at least 6 pounds more than the girl?

### Solution Let $X$ and $Y$ denote the weights of the selected boy and girl, respectively. We want $P(X \ge Y + 6) = P(X - Y \ge 6)$. By the theorem, $X - Y$ is normally distributed with mean $100 - 90 = 10$ and variance $5^2 + 6^2 = 61$. So,

```
$$P(X - Y \ge 6) = P\left(\frac{X - Y - 10}{\sqrt{61}} \ge \frac{6 - 10}{\sqrt{61}}\right)$$
$$= P(Z \ge -0.5121) \approx 0.6957.$$
```

More generally,

### Theorem A.11 Let $X_1, X_2, ..., X_n$ be independent normal random variables with mean $\mu_i$, variance $\sigma_i^2$, $i = 1, 2, ..., n$, respectively. Let $a_1, a_2, ..., a_n$ be arbitrary constants. Then $a_1 X_1 + a_2 X_2 + \cdots + a_n X_n$ is a normal random variable with mean $a_1 \mu_1 + a_2 \mu_2 + \cdots + a_n \mu_n$ and variance $a_1^2 \sigma_1^2 + a_2^2 \sigma_2^2 + \cdots + a_n^2 \sigma_n^2$.

### Corollary A.2 Let $X_1, X_2, ..., X_n$ be independent normal random variables with common mean $\mu$ and common variance $\sigma^2$. Let $\bar{X}$ denote the sample mean. Then $\bar{X}$ is normally distributed with mean $\mu$ and variance $(\sigma^2/n)$.

### Example A.5 The amount of coffee a machine dispenses is normally distributed with mean 8 ounces and variance 0.47 ounces. If 10 cups of coffee dispensed from this machine are chosen at random, what is the probability that the average amount of coffee is more than 8.5 ounces?

### Solution The amount of coffee in one cup is a random variable with mean $\mu = 8$ and standard deviation $\sigma = \sqrt{0.47}$. If $\bar{X}$ denotes the mean of 10 cups of coffee, then $\bar{X}$ is distributed normally with mean 8 ounces and standard deviation $\sqrt{0.47}/\sqrt{10} \approx 0.2168$. Thus,

$P(\bar{X} > 8.5) = P \left( \frac{\bar{X} - 8}{0.2168} > \frac{8.5 - 8}{0.2168} \right) \approx P(Z > 2.3062) = 1 - P(Z \le 2.3062) = 0.0105.$

## A.7 HIGHER MOMENTS AND THE MOMENT GENERATING FUNCTION

The material in this section is used in Sections 2.7, B.9, and B.10. The mean and standard deviation of a normal distribution describe its center and spread. Every normal distribution has the same basic shape, so the mean and standard deviation completely determine a normal distribution. To describe nonnormal variables, it is also useful to describe how asymmetrical the variable is and how peaked. All four characteristics, center, spread, asymmetry, and peakedness, are based on moments of a variable.

### Definition A.9 Let $X$ be a random variable with mean $\mu$. For a positive integer $n$, the $n$th moment of $X$ is

$\mu'_n = E [ X^n ], \quad (A.6)$

and the $n$th central moment of $X$ is

$\mu_n = E [ (X - \mu)^n ], \quad (A.7)$

provided $\int_{-\infty}^{\infty} |x|^n f(x) dx < \infty$, where $f$ denotes the pdf of $X$.
