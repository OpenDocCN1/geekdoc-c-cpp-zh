```
Prob[\hat{R}_{t+1}(R_t) = r] = \frac{(\bar{\lambda}_t^{response}(R_t + x_t^{enroll}))^r e^{-\bar{\lambda}_t^{response}(R_t + x_t^{enroll})}}{r!}.
```

We can use a truncated Poisson distribution for \(\hat{R}_{t+1}\), where we have to recognize that the number of patients that join the trial is limited by the number of potential patients given by \(R_{t+1} = R_t + x_t^{enroll}\). Let

```
\(\bar{R}_t = \bar{\lambda}_t^{response}(R_t + x_t^{enroll})\)
```

be the expected number of patients that will volunteer for the trial (given \(R_t\)) and

```
P_{R_{t+1}}(r|x_t^{enroll}, \bar{R}_t) = Prob[\hat{R}_{t+1}(x_t^{enroll}) = r|\bar{R}_t].
```

We write \(P_{\hat{R}_{t+1}}(x_t|x_t^{enroll}, \bar{R}_t)\) as a function of \(x_t^{enroll}\) and \(\bar{R}_t\) to reflect its dependence on the decision and on the number of patients \(R_{t+1} = R_t + x_t^{enroll}\). The truncated Poisson distribution is then given by

```
P_{R_{t+1}}(r|x_t^{enroll}, \bar{R}_t) = \left\{ \begin{array}{ll} \frac{(R_t)^r e^{-R_t}}{r!} & r=0, \dots, x_t^{enroll}-1 \\ 1 - \sum_{r=0}^{x_t^{enroll}-1} P_{R_{t+1}}(r|x_t^{enroll}, \bar{R}_t) & r = R_t + x_t^{enroll} \end{array} \right.
```

For a population process such as this, a Poisson process is a good starting point. It enjoys the property that the mean equals the variance which equals \(\bar{R}_t\).

# 14.3.2 The success probability \(\rho^{true}\)

The successes are driven by the underlying, but unobservable, probability that the treatment will create a success in a patient during a week. We use the Bayesian style of assigning a probability distribution to \(\rho^{true}\). There are three ways to represent the distribution of our belief about \(\rho^{true}\):

+   A uniform prior, where we would assume that \(\rho^{true}\) is uniformly distributed between 0 and 1.

+   A beta distribution with parameters \((\alpha_0, \beta_0)\).