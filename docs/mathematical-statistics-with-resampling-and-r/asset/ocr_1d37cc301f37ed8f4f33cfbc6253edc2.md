seniors in the town of Sodor are much brighter than the country as a whole, so you decide to conduct a test. In a random sample of 25 seniors, you find the mean SAT math score to be 555. You assume that the standard deviation of math scores in Sodor are the same as the national standard deviation of \(\sigma = 116\). Is this sufficient evidence to conclude that Sodor seniors are smarter, or could a mean score of 555 be attributable to random variability?

The parameter of interest is \(\mu\), the mean math SAT score in Sodor. The hypotheses are as follows:

\(H_0: \mu = 515 \text{ versus } H_A: \mu > 515.\)

As in Section 3.3, to determine the null distribution, we assume that the null hypothesis is true; here we assume that the data are from a normal distribution with mean 515 and standard deviation 116. Thus, the sample mean \(\bar{x}\) comes from \(N(515, 116^2/25)\). We standardize

\(z = \frac{555 - 515}{116/5} = 1.724 \sim N(0, 1).\)

How likely is this? We compute the \(P\)-value, \(P(Z \ge 1.724) = 0.043\). So if the null hypothesis is true, then only 4.3% of samples of size 25 give rise to a mean as extreme as 555. This is (mild) evidence against the null hypothesis, so we conclude that Sodor seniors are better than the national pool of seniors (at least as measured by the SAT)

Now, suppose in the previous example, we are not willing to assume that the variability of scores in Sodor is the same as the variability in the national scores. We test the same hypotheses, but now estimate the standard error from the data, using \(s/\sqrt{n}\) in place of \(\sigma/\sqrt{n}\). Suppose \(s = 120\). Then the test statistic is

\(t = \frac{\bar{x} - \mu}{s/\sqrt{n}} = \frac{555 - 515}{120/5} = 1.67.\)

We saw previously that \(t = (\bar{x} - \mu)/(s/\sqrt{n})\) has a Student's \(t\) distribution with \((n - 1)\) degrees of freedom (page 172), so that is the null distribution. The one-sided \(P\)-value is \(P(T \ge 1.67) = 0.0543\), so about 5.4% of samples of size 25 from \(N(515, \sigma^2)\) would give us a statistic this large or larger. Thus, at a 5% significance level, we would conclude that we do not have enough evidence to support the claim that Sodor seniors score, on average, higher than the national pool of seniors.

Thus, in these two examples, we see a common theme: we calculate a test statistic from the data and then find or estimate the distribution for this test statistic assuming the null hypothesis is true. In permutation testing, the reference distribution is the permutation distribution obtained by permuting the data. Here, the reference distributions are parametric distributions: the normal distribution and the \(t\) distribution.