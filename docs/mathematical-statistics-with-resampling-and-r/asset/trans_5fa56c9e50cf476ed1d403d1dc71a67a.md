

Hence,

\( P(\bar{X} > 3) = P \left( \frac{\bar{X} - 5/2}{\sqrt{(5/2)^2}/\sqrt{30}} > \frac{3 - 5/2}{\sqrt{(5/2)^2}/\sqrt{30}} \right) \approx P(Z > 2.4495) = 0.0072 \)

We can also simulate the sampling distribution in R.

```
R Note:

my.means <- numeric(1000)
for (i in 1:1000) {
  x <- rgamma(30, shape = 5, rate = 2)
  my.means[i] <- mean(x)
}

hist(my.means)
dev.new()       # open new graphics device
qqnorm(my.means)
qqline(my.means)
```

The approximate mean, standard error, and an empirical check of the probability that the sample mean is greater than 3 are given by:

```
> mean(my.means)    # output will vary
[1] 2.464278
> sd(my.means)
[1] 0.2030441
> mean(my.means > 3)  # empirical check of P(Mean > 3)
[1] 0.007
```

The sampling distribution is shown in Figure 4.8.

### Example 4.8

A friend has a set of 17 numbers that he claims were randomly drawn from a gamma distribution with parameters \( r = 100 \) and \( \lambda = 5 \). You compute the sample mean to be 21.9. Should you be suspicious of his claim?

### Solution

For \( X \sim \text{Gamma}(100, 5) \) the mean and variance are \( \mu = 100/5 = 20 \) and \( \sigma^2 = 100/5^2 = 4 \). Using the CLT, we compare \( z = (21.9 - 20)/(2/\sqrt{17}) = 2.4533 \) to a standard normal distribution. Since \( P(Z \ge 2.4533) = 0.0071 \), a random sample of size 17 with mean 21.9 or larger from Gamma(100, 5) is relatively rare. Yes, you are justified in being suspicious of your friend's claim.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_102_0.png)

## 4.3.1 CLT for Binomial Data

An important special case is the use of the CLT for binomial data.

### Example 4.9 Toss a fair coin 300 times. Find the approximate probability of getting at most 160 heads.

**Solution** Let $X_1, X_2, \dots, X_{300}$ denote Bernoulli random variables (1 for heads, 0 for tails). Then $E[X_i] = 1/2$ and $\text{Var}[X_i] = 1/4, i = 1, 2, \dots, 300$. Now $\bar{X}$, which gives the proportion of heads, is approximately normal with mean 1/2 and standard error $(1/2)/\sqrt{300} = 0.029$. Thus, $P(\bar{X} \le 160/300) = P\left(\frac{\bar{X} - 0.5}{0.0289} \le \frac{0.5333 - 0.5}{0.0289}\right) = P(Z \le 1.1522) = 0.875$.

We generally take a shortcut in problems such as these. Note that $X = \sum_{i=1}^n X_i$ is a binomial random variable, and $\bar{p} = \bar{X} = X/n$. So rather than expressing the problem as a sum of the Bernoulli random variable, we work directly with the binomial variable, using the following corollary to the CLT:

### Corollary 4.2 Let $X \sim \text{Binom}(n, p)$ be a binomial random variable and $\hat{p} = X/n$, the proportion of successes. Then for sufficiently large $n$, the sampling distribution of $\hat{p}$ is approximately normal with mean $p$ and standard deviation $\sqrt{p(1-p)/n}$. Similarly, the sampling distribution of $X$ is approximately normal with mean $np$ and standard deviation $\sqrt{np(1-p)}$. 

**Proof** A binomial variable $X$ can be written as $X = \sum_{i=1}^n X_i$, where $X_1, X_2, \dots, X_n \overset{i.i.d.}{\sim} \text{Bern}(p)$ with $E[X_i] = p$ and $\text{Var}[X_i] = p(1-p)$. Then $\bar{X} = (X_1 + X_2 + \dots + X_n)/n$ is the proportion of 1's, more commonly denoted by $\hat{p}$. By the CLT, for \( n \) sufficiently large, the sampling distribution of \(\hat{p}\) is approximately normal with mean \( p \) and standard error \(\sqrt{p(1-p)/n}\).

Furthermore, if \(\hat{p}\) is approximately normal, then \( X = n\hat{p} \) is also normal, since any linear transformation of a normal variable is also normal.

### Example 4.10

According to the 2004 American Community Survey, 28% of adults over 25 years old in Utah have completed a bachelor's degree. In a random sample of 64 adults over 25 years old from Utah, what is the probability that at least 30% have a bachelor's degree?

### Solution

The sampling distribution of \(\hat{p}\) is approximately normal with mean 0.28 and standard error \(\sqrt{0.28(1-0.28)/64} = 0.056\). Standardizing, we find

\( P(\hat{p} \ge 0.30) = P(Z \ge \frac{0.30 - 0.28}{0.056}) = P(Z \ge 0.356) = 0.361. \)

That is, the probability that at least 30% of those in the sample have a bachelor's degree is 0.361.

### Example 4.11

Let \( X \) be a binomial random variable, \( X \sim \text{Binom}(120, 0.3) \). Compute \( P(X \le 25) \).

### Solution

An exact solution would require calculating \( P(X \le 25) = \sum_{k=0}^{25} \binom{120}{k} 0.3^k 0.7^{120-k} \). We use Corollary 4.2 instead.

\( P(X \le 25) = P(\frac{X}{120} \le \frac{25}{120}) \)

\( = P \left( \frac{\hat{p} - 0.3}{\sqrt{0.3(1-0.3)/120}} \le \frac{0.2083 - 0.3}{\sqrt{0.3(1-0.3)/120}} \right) \)
\( \approx P(Z \le -2.0193) = 0.014. \)

The exact probability is 0.0159, so the CLT approximation underestimates the exact probability by about 0.0017. This is a large error, over 10% of the exact answer.

We need to do better, so we turn to a continuity correction.

### R Note.

To compute \(\binom{n}{k} p^k (1-p)^{n-k}\), use the `dbinom` command.

For instance, \(\binom{120}{25} 0.3^{25} 0.7^{95}\),

```
> dbinom(25, 120, .3)
[1] 0.006807958
```

The command `pbinom` computes cumulative probabilities for the binomial distribution; that is, it computes the cumulative mass function. For instance, to calculate \(\sum_{k=0}^{25} \binom{120}{k} 0.3^k 0.7^{120-k}\),

```
> pbinom(25, 120, .3)
[1] 0.01593170
```

![](img/8b39554766b5ae2263c68dd2c62fa4d6_104_0.png)

FIGURE 4.9 Binomial distribution with n = 10 and p = 0.5, with CLT approximation, and P(X = 3 or 4) highlighted.

## 4.3.2 Continuity Correction for Discrete Random Variables

A binomial variable X is a discrete random variable, but the CLT approximation uses a continuous density. We can improve the approximation of the CLT for binomial and other discrete data using a continuity correction. This is best explained visually.

Consider the case of tossing 10 coins and estimating the probability that either 3 or 4 coins come up. X ~ Binom(10, 0.5), and our goal is to estimate P(3 <= X <= 4). Consider Figure 4.9 that shows the exact probabilities for the binomial distribution overlaid with the CLT normal approximation density. The desired probability corresponds to the area of the two shaded bars, each with width 1.0 and heights f(3) and f(4), respectively. To approximate the shaded region using an area under the normal curve, it would be better to use the integral $\int_{2.5}^{4.5} g(x)dx$ rather than $\int_{3}^{4} g(x)dx$, where g is the corresponding normal density.

To do the corresponding calculations, we express each inequality in two different ways and then split the difference, ultimately adding or subtracting 0.5 to each end. In this case, there are two inequalities inside the probability, 3 <= X and X <= 4; we handle these separately. Remember that X is discrete, so P(3 <= X) = P(2 < X) = P(2.5 < X); similarly, P(X <= 4) = P(X < 5) = P(X < 4.5). In each case, we split the difference between the two ways to express the boundaries using whole numbers. This yields

```
P(3 <= X <= 4) = P(2.5 < X < 4.5)
\approx P\left(\frac{2.5 - 5}{1.58} \le Z \le \frac{4.5 - 5}{1.58}\right) = 0.319.
```

This is not far from the exact answer of 0.322. In contrast, without the continuity correction, the estimate would be 0.161, only about half as large as desired.

In the American Community Survey in Example 4.10, 30% of a sample of size 64 is 19.2 people, so the example is really asking for the probability of at least 20 people having a bachelor's degree.

```
P(X \ge 19.2) = P(X \ge 20)
= P(X > 19.5)
\approx P\left( Z > \frac{19.5 - (64)(0.28)}{\sqrt{64(0.28)(0.72)}} \right)
= P(Z > 0.440) = 0.330.
```

The probability that at least 20 people have a bachelor's degree is about 33%; in contrast, the estimate without the correction was 36%, and the exact answer is 32.4%. In the Example 4.11,

```
P(X \le 25) = P(X < 25.5)
\approx P\left( Z < \frac{25.5 - 36}{\sqrt{120(0.3)(0.7)}} \right)
= P(Z \le -2.092) = 0.018.
```

This is even further off than without the continuity correction! It turns out that the CLT is not very accurate for skewed distributions unless sample sizes are much larger, especially in the tails of distributions, and with a z-score of -2.092, we are fairly far in the tail. We will discuss the accuracy of the CLT in more detail later. In this case, we fixed a small error in a direction that exacerbated a larger error. Applying the same method elsewhere in the distribution would generally not be so unlucky.

### Example 4.12

According to the Centers for Disease Control, about 22.9% of adults in Kentucky are everyday smokers. In a random sample of 700 adults in Kentucky, what is the probability that between 150 and 170 of them are everyday smokers?

### Solution

Let X denote the number of everyday smokers in the sample. Then $X \sim \text{Binom}(700, 0.229)$, with expected value $np = 700 \times 0.229 = 160.3$ and standard error $\sqrt{700(0.229)(1 - 0.229)} = 11.117$. We find

```
P(150 \le X \le 170) = P(149.5 < X < 170.5)
= P\left( \frac{149.5 - 160.3}{11.117} \le Z \le \frac{170.5 - 160.3}{11.117} \right)
\approx \Phi(0.9175) - \Phi(-0.9715) = 0.655.
```

## 4.3.3 Accuracy of the Central Limit Theorem

The usual rule of thumb, found in most textbooks, is that the CLT is reasonably accurate if $n \ge 30$, unless the data are quite skewed. For binomial data, the common

