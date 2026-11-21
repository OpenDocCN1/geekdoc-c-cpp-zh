rule of thumb is to use the CLT, with continuity correction, if both \(np \ge 10\) and \(n(1-p) \ge 10\).

These rules are wishful thinking, dating to a pre-computer age when one had few realistic alternatives to using the CLT because most other methods were computationally infeasible. We can obtain better approximations using simulation-based methods, including permutation tests (Chapter 3) and bootstrapping (Chapter 5); in addition, these methods provide a way to check the accuracy of the CLT based on a set of data. The CLT is exact if the population is normal (Corollary A.2). For nonnormal populations, the biggest problem is skewness, followed by discreteness. If the population is symmetric, the sampling distribution of the mean may be very close to normal for quite small \(n\). If not, it may be nonnormal even for very large \(n\). There is an expanded version of the CLT approximation for continuous data (obtained using a particular Taylor series, known as an Edgeworth approximation):

```
P\left(\frac{\bar{X} - \mu}{\sigma/\sqrt{n}} \le z\right) \approx \Phi(z) + \frac{\kappa_3}{6\sqrt{n}}(z^2 - 1)\Phi'(z), \quad (4.5)
```

where \(\Phi(z)\) is the standard normal density, \(\Phi'(z)\) is its derivative, and \(\kappa_3 = E(X - \mu)^3)/\sigma^3\). This can be used in its own right, or the term

```
\frac{\kappa_3}{6\sqrt{n}}(z^2 - 1)\Phi'(z) \quad (4.6)
```

can be used to estimate the error of the CLT approximation. We can use this approximation to estimate necessary sample sizes for prescribed accuracy for two examples considered above, the exponential and binomial.

We will focus on the error of the CLT approximation at \(z = 2.33\) since the probability \(P(X > x) \approx 0.01\) is important in statistical practice (\(x = \mu + 2.33\sigma/\sqrt{n}\)). What size \(n\) ensures an error of at most 10%, that is, that the true probability is between 0.009 and 0.011? For exponential distributions, \(\kappa_3 = 2\). Setting \(0.001 = \frac{\kappa_3}{6\sqrt{n}}(1-z^2)\Phi'(z)\) and solving for \(n\) in Equation 4.6 results in \(n \ge 1536\), a far cry from the rule \(n \ge 30\)! The approximation Equation 4.5 is not far off; exact calculations indicate that \(n \ge 1541\) is required.

In the binomial case, again assuming an error of 0.001, Equation 4.5 can be used to obtain the rule that \(np \ge 384\) and \(n(1-p) \ge 384\) for \(z = 2.33\). In either case, the point is that for skewed samples, the old rules of thumbs for when the CLT is appropriate are not necessarily valid. The CLT is often fine for quick-and-dirty approximations, but use caution when accuracy is important.

# ## 4.3.4 CLT for Sampling Without Replacement

When working with finite populations, one typically samples without replacement. Thus, a random sample \(X_1, X_2, \dots, X_n\) is not independent and we cannot invoke the usual CLT to say that \(\bar{X}\) is asymptotically normally distributed. In fact, \(n \to \infty\) is impossible because the sample size \(n\) is bounded above by the size \(N\) of the population! However, in 1960, Jaroslav Hajek proved a version of the CLT for sampling without