exponential distribution translated right 700 units:

\( g(x) = \left\{ \begin{array}{ll} \lambda \exp(-\lambda x), & x \ge 700, \\ 0, & x < 700. \end{array} \right. \) (11.20)

This "wastes" no observations for values of \( x \) where \( h(x) = 0 \). To use this, we must choose \( \lambda \). For a start, we will try using an exponential distribution with the same standard deviation as the normal distribution \( f \). The relative efficiency is about 102, about four times better than using a normal distribution for importance sampling.

```
R Note (European Option Continued):
lambda <- 1 / sigma # same standard deviation as the normal
X3 <- K + rexp(N, lambda) # g ~ shifted exponential
w3 <- dnorm(X3, mu, sigma) / dexp(X3 - K, lambda)
Y3 <- pmax(0, X3-K) *w3
mean(Y3)
sd(Y3) / sqrt(N)
sd(Y3) / sd(payout)
var(payout) / var(Y3)
plot(X3[1:300], Y3[1:300], pch="*", xlab = "X",
ylab = "Y = h(X) f(X)/g(X) *")
```

A scatter plot of the resulting \( Y \) versus \( X \) is shown in Figure 11.8. \( Y \) is initially small, then large, then small, indicating that \( g \) was too large at both ends, relative to \( g^* \). Changing \( \lambda \) could help at either end, at the cost of making the other end worse.

![](bbox=[0.28, 0.61, 0.72, 0.85])

**FIGURE 11.8** Importance sampling for the European option example, where \( X \stackrel{\text{iid}}{\sim} g \) is exponential and \( Y = h(X)f(X)/g(X) \).