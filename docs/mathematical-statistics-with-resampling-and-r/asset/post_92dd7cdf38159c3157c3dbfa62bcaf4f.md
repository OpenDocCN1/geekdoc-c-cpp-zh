
| Outcome | Disease | No Disease |
|---|---|---|
| Drug | 2 | 8 |
| Placebo | 5 | 5 |

- (a) For a test of homogeneity, what are the expected cell counts?

- (b) If the drug is not effective, then every patient is equally likely to contract the disease. In that case, if 7 patients out of 20 contract the disease, what is the probability that 2 of them are in the treatment group?

- (c) In that case, what is the probability that two or fewer of them are in the treatment group?

- 27. At a university, 15 juniors and 20 seniors volunteer to serve as a special committee that requires 8 members. A lottery is used to select the committee from among the volunteers. Suppose the chosen students consist of six juniors and two seniors.

  - (a) For a test of homogeneity, what are the expected counts?

  - (b) If the selection had been random, what is the probability of the committee having exactly two seniors?

  - (c) If the selection had been random, what is the probability that the committee would have two or fewer seniors?

  - (d) Is there evidence that the selection was not random?

- 28. In the sampling version of permutation testing, the one-sided \( P \)-value is \( \hat{P} = (X + 1)/(N + 1) \), where \( X \) is the number of permutation test statistics that are as large or larger than the observed test statistic. Suppose the true \( P \)-value (for the exhaustive test, conditional on the observed data) is \( p \).

  - (a) What is the variance of \( \hat{P} \)?

  - (b) What is the variance of \( \hat{P}_2 \) for the two-sided test (assuming that \( p \) is not close to 0.5, where \( p \) is the true one-sided \( P \)-value)?

- 29. Consider a \( 2 \times 2 \) contingency table. Using the notation of Table 3.6,

  - (a) Show that \( (N_{ij} - \hat{E}(N_{ij}))^2 \) has the same value for all \( i, j \).

  - (b) Using (a), show that \( C = (n(N_{11}N_{22} - N_{12}N_{21}))^2 / R_1 R_2 C_1 C_2 \).

  - (c) Verify that (b) yields the same value of \( C \) as Equation 3.3 for the \( 2 \times 2 \) table:

| | \( B_1 \) | \( B_2 \) |
|---|---|---|
| \( A_1 \) | 6 | 8 |
| \( A_2 \) | 10 | 12 |

- 30. Consider a test for independence of two variables that have the following 2 x 2 table:

| | \( B_1 \) | \( B_2 \) |
|---|---|---|
| \( A_1 \) | \( m \) | 10 |
| \( A_2 \) | 10 | \( m \) |

What value(s) of \( m \) would lead to a conclusion that the two variables are not independent at the \( \alpha = 0.05 \) significance level?

## 4 SAMPLING DISTRIBUTIONS

During an election year, pollsters may want to gauge how the voters feel about a particular issue. For instance, what proportion p of registered voters in a state intend to vote “Yes” on a referendum? From one random sample of size n = 1000, the pollsters might calculate a sample proportion of p̂ = 0.47. However, a different sample of the same size might have yielded p̂ = 0.49, or maybe even 0.37. To gauge the accuracy of the original estimate, we need to understand how these proportions p̂ vary from sample to sample.

In Chapter 3, we saw examples of a permutation distribution: all possible values of a test statistic obtained by permuting the data among two groups. By comparing the observed test statistic to the null distribution, we could quantify how unusual the observed test statistic was. There are many other situations where we want to know something about how a statistic varies due to random sampling.

### 4.1 SAMPLING DISTRIBUTIONS

Toss a fair coin n = 10 times and note the proportion of heads p̂. If you repeat the experiment, you probably would not get exactly the same proportion of heads. If you toss 50 sets of 10 coin flips, you might see outcomes (i.e., proportions of heads, p̂) such as those shown in Figure 4.1.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_93_0.png)

**FIGURE 4.1** Distribution of $\hat{p}$ after 50 sets of 10 tosses.

Although proportions between 0.3 and 0.7 occur most often, we see there is a proportion as low as 0.1 heads or as high as 0.9. If you do this yourself, you might be “lucky” and obtain a sample proportion as low as 0, or as high as 1!

Figure 4.2 shows the result from 5000 sets of 10 tosses done using a computer. This distribution is (an approximation to) the sampling distribution of $\hat{p}$. The most likely outcome is 0.5, followed by 0.4 and 0.6, and so on—values farther from 0.5 are less likely. The distribution is bell shaped and centered approximately at 0.50; the sample mean is 0.504. The standard deviation is 0.157; we call the standard deviation of a statistic a standard error.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_93_1.png)

**FIGURE 4.2** Distribution of $\hat{p}$ after 5000 sets of 10 tosses.

**Definition 4.1** Let X be a random sample (e.g., \(X_1, X_2, ..., X_n\) in the case of a sample from a single population) and let \(T = h(X)\) denote some statistic. The *sampling distribution* of \(T\) is its probability distribution.

The permutation distributions in Chapter 3 are sampling distributions, as is the above example. The key point is that a sampling distribution is the distribution of a *statistic* that summarizes a data set, and represents how the statistic varies across many random data sets. A histogram of one set of observations drawn from a population does not represent a sampling distribution. A histogram of permutation means, each from one sample, does represent a sampling histogram.

**Definition 4.2** The standard deviation of a sampling distribution is called the *standard error*. We use the notation SE[T] to denote the standard error for the sampling distribution of a statistic \(T\) and \(\widehat{SE}[T]\) to denote any estimate of the standard error for the sampling distribution of \(T\).

Let us consider another example.

**Example 4.1** Suppose a population consists of four numbers, \(w_1 = 3, w_2 = 4, w_3 = 6,\) and \(w_4 = 6\); the population mean and standard deviation are \(\mu = 4.75\) and \(\sigma = 1.299\), respectively. If we draw samples of size \(n = 2\) (with replacement), there are 16 unique samples, with the following sample means:

| Sample | \(w_1, w_1\) | \(w_1, w_2\) | \(w_1, w_3\) | \(w_1, w_4\) | \(w_2, w_1\) | \(w_2, w_2\) | \(w_2, w_3\) | \(w_2, w_4\) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Mean | 3 | 3.5 | 4.5 | 4.5 | 3.5 | 4 | 5 | 5 |
| Sample | \(w_3, w_1\) | \(w_3, w_2\) | \(w_3, w_3\) | \(w_3, w_4\) | \(w_4, w_1\) | \(w_4, w_2\) | \(w_4, w_3\) | \(w_4, w_4\) |
| Mean | 4.5 | 5 | 6 | 6 | 4.5 | 5 | 5 | 6 |

The sampling distribution for the mean of samples of size 2 (with replacement) from the given population is shown in Figure 4.3. The range is from 3 to 6, with mean

![](img/8b39554766b5ae2263c68dd2c62fa4d6_94_0.png)

**FIGURE 4.3** Dot plot for sampling distribution of sample means.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_95_0.png)

**FIGURE 4.4** Density for the exponential distribution with \(\lambda = 1/15\).

4.75 and standard deviation (standard error) \(1.299/\sqrt{2} = 0.9186\) (both agreeing with Theorem A.5).

**Example 4.2** Let us simulate the sampling distribution for the mean of an exponential distribution with pdf \(f(x) = 1/15e^{-x/15}\) (\(\lambda = 1/15\)) (see Figure 4.4). Recall that the mean and the standard deviation are both \(1/\lambda = 15\).

We draw samples of size \(n = 100\) from this distribution. From Theorem A.5, the mean of the sampling distribution of \(\bar{x}\) is 15 and the standard error is \(15/\sqrt{100}\).

**R Note:**

The following commands draw 1000 random samples of size 100 from the exponential distribution with \(\lambda = 1/15\), compute the mean of each sample, and store this mean in the vector my.means.

```r
my.means <- numeric(1000)    # space for results (vector of 0's)
for (i in 1:1000)
{
  x <- rexp(100, rate = 1/15)  # draw random sample of size 100
  my.means[i] <- mean(x)       # compute mean, save in position i
}
hist(my.means)
dev.new()                      # open new graphics device
qqnorm(my.means)
qqline(my.means)
```
