
Now we can write our search over policies \(\pi\) in a more practical way as searching over function classes \(f \in \mathcal{F}\), and then searching over parameters \(\theta^f \in \Theta^f\), where \(\Theta^f\) tells us the range of possible values (capturing at the same time the dimensionality of \(\theta^f\)).

The way that we designed the policies in this section may seem somewhat ad hoc, but this in fact is precisely how many policies are designed (including buy-sell strategies used by major hedge funds). Many types of policies are possible, some of which will perform better than others; we focus on these as illustrative examples. There is an art to designing policies which parallels the art of designing statistical models for estimation.

## 2.5 Policy evaluation

We indicated above that we can evaluate a policy by simulating it using

```
\(\hat{F}^\pi(\omega) = \sum_{t=0}^{T-1} p_t(\omega) X^t(S_t(\omega)),\)
```

where \(\omega\) is used to represent a sample path of realizations of whatever exogenous random variables are used in the model. Table 2.2 illustrates a series of sample paths of prices. For example, imagine that we are using the “sell-low” policy with \(\theta^{sell-low} = \$42\). Now consider testing it on sample path \(\omega^5\). The result would be

```
\(\hat{F}^{sell-low}(\omega^5) = \$41.53,\)
```

since $41.53 is the first price that falls below $42. If none of the prices fall below our sell point, then all of our policies are designed to sell at the end.

We can then evaluate each policy (both the class of policy, and the parameters for that class) by doing repeated simulations and taking an average. We write this as

```
\(\overline{F}^\pi = \frac{1}{N} \sum_{n=1}^N \hat{F}^\pi(\omega^n).\)
```

Sometimes we need to express a confidence interval, since \(\overline{F}^\pi\) is nothing more than a statistical estimate. We would first compute an

Table 2.2: Illustration of a set of price paths.

| | t = 1 | t = 2 | t = 3 | t = 4 | t = 5 | t = 6 | t = 7 | t = 8 |
|---|---|---|---|---|---|---|---|---|
| \(\omega^n\) | \(P_1\) | \(P_2\) | \(P_3\) | \(P_4\) | \(P_5\) | \(P_6\) | \(P_7\) | \(P_8\) |
| \(\omega^1\) | 42.67 | 45.53 | 47.07 | 47.56 | 47.80 | 48.43 | 46.93 | 46.57 |
| \(\omega^2\) | 46.35 | 43.15 | 42.51 | 40.51 | 41.50 | 41.00 | 39.16 | 41.11 |
| \(\omega^3\) | 43.17 | 45.16 | 45.37 | 44.30 | 45.35 | 47.23 | 47.35 | 46.30 |
| \(\omega^4\) | 45.24 | 45.67 | 46.18 | 46.22 | 45.69 | 44.24 | 43.77 | 43.57 |
| \(\omega^5\) | 47.68 | 46.32 | 46.14 | 41.53 | 44.84 | 45.17 | 44.92 | 46.09 |
| \(\omega^6\) | 47.83 | 44.70 | 43.05 | 43.77 | 42.61 | 44.32 | 44.16 | 45.29 |
| \(\omega^7\) | 45.11 | 43.67 | 43.14 | 44.78 | 43.12 | 42.36 | 41.60 | 40.83 |
| \(\omega^8\) | 46.78 | 44.98 | 44.53 | 45.42 | 46.43 | 47.67 | 43.68 | 49.03 |
| \(\omega^9\) | 43.16 | 44.57 | 45.99 | 47.38 | 45.51 | 46.27 | 46.02 | 45.09 |
| \(\omega^{10}\) | 46.57 | 45.01 | 46.73 | 42.08 | 47.40 | 49.14 | 49.03 | 48.74 |

estimate of the variance of our random variable \(\hat{F}^\pi\), which we do using

```
\((\hat{\sigma}^\pi)^2 = \frac{1}{N-1} \sum_{n=1}^N (\hat{F}^\pi(\omega^n) - \overline{F}^\pi)^2.\)
```

We then get our estimate of the variance of our average \(\overline{F}^\pi\) using

```
\((\bar{\sigma}^\pi)^2 = \frac{1}{N} (\hat{\sigma}^\pi)^2.\)
```

From this, we can construct a confidence interval to compare two policies which we might call \(\pi^A\) and \(\pi^B\). Let \(\mu^\pi\) be the true performance of policy \(\pi\), where \(\overline{F}^\pi\) is our statistical estimate of \(\mu^\pi\). We would like to get a confidence interval for the difference \(\mu^{\pi^A} - \mu^{\pi^B}\). Our best estimate of this difference is \((\overline{F}^{\pi^A} - \overline{F}^{\pi^B})\). The variance of this difference is

```
\(Var(\overline{F}^{\pi^A} - \overline{F}^{\pi^B}) = (\bar{\sigma}^{\pi^A})^2 + (\bar{\sigma}^{\pi^B})^2,\)
```

where we assume that the estimates \(\overline{F}^{\pi^A}\) and \(\overline{F}^{\pi^B}\) are independent, which means that each policy is being tested on a different random sample of prices. When this is the case, we would compute our confidence interval using

```
\(\mu^{\pi^A} - \mu^{\pi^B} \in \left( \overline{F}^{\pi^A} - \overline{F}^{\pi^B} \pm z_\alpha \sqrt{(\bar{\sigma}^{\pi^A})^2 + (\bar{\sigma}^{\pi^B})^2} \right),\)
```

where \(z_\alpha\) is the value of \(z\) such that a normally distributed random variable \(Z\) is greater than \(z\) with probability \(\alpha\). For example, \(z_{.05} = 1.645\), which means \(Prob[Z \ge 1.645] = .05\).

A better approach is to use the same samples to evaluate each policy. For example, we could test each policy on the same sample path \(\omega\) chosen from Table 2.2. Testing our policies this way, we would get \(\hat{F}^{\pi^A}(\omega)\) and \(\hat{F}^{\pi^B}(\omega)\) (using the same set of prices \(p_t(\omega)\)), and then compute the difference

\(\delta \hat{F}^{A-B}(\omega) = \hat{F}^{\pi^A}(\omega) - \hat{F}^{\pi^B}(\omega).\)

Now we compute the average difference

\(\delta \bar{F}^{A-B} = \frac{1}{N} \sum_{n=1}^N \delta \hat{F}^{A-B}(\omega^n),\)

and the variance

\((\delta \hat{\sigma}^{A-B})^2 = \frac{1}{N} \left( \frac{1}{N-1} \sum_{n=1}^N (\delta \hat{F}^{A-B}(\omega^n) - \delta \bar{F}^{A-B})^2 \right).\)

Note that the variance \((\delta \hat{\sigma}^{A-B})^2\) will be smaller than the variance when independent samples are used. The confidence interval for the difference would then be

\(\delta \mu^{A-B} \in (\delta \bar{F}^{A-B} - z_\alpha \sqrt{\delta \bar{\sigma}^{A-B}}, \delta \bar{F}^{A-B} + z_\alpha \sqrt{\delta \bar{\sigma}^{A-B}}).\)

Computing confidence intervals may be useful when comparing different classes of policies. Alternatively, we may be comparing the performance of two physical designs (e.g. the speed of two machines or the locations of a facility). The choice of policy closely parallels any design decision for a system.

## 2.6 Extensions

### 2.6.1 Time series price processes

Imagine that we want a somewhat more realistic price process that captures autocorrelation over time. We might propose that

\(p_{t+1} = \eta_0 p_t + \eta_1 p_{t-1} + \eta_2 p_{t-2} + \varepsilon_{t+1}, \quad (2.18)\)

where we still assume that the random noise \(\varepsilon_t\) is independent (and identically distributed) over time. We are also going to assume for the moment that we know the coefficients \(\eta = (\eta_0, \eta_1, \eta_2)\).

This price model requires a subtle change in our model, specifically the state variable. We are going to replace our old transition equation for prices, (2.2), with our new time series model given in (2.18). To compute \(p_{t+1}\), it is no longer enough to know \(p_t\), we now also need to know \(p_{t-1}\) and \(p_{t-2}\). Our state variable would now be given by

\(S_t = (R_t, p_t, p_{t-1}, p_{t-2}).\)

For the policies we have considered above, this does not complicate our model very much. Later, we are going to introduce policies where the additional variables represent a major complication.

### 2.6.2 Time series price process with learning

Now assume that our time series price process is given by

\(p_{t+1} = \bar{\eta}_0 p_t + \bar{\eta}_1 p_{t-1} + \varepsilon_{t+1},\) (2.19)

where \(\varepsilon \sim N(0, 4^2)\) and where \(\bar{\eta}_t = (\bar{\eta}_{t0}, \bar{\eta}_{t1})\) is our *estimate* of \(\eta\) given what we know at time \(t\) (in the previous section, we assumed \(\eta\) was known).

There are simple formulas that govern the updating of \(\bar{\eta}_t\) to \(\bar{\eta}_{t+1}\) given our estimates \(\bar{\eta}_t\) and the observation of the next price \(p_{t+1}\).

We first let

\(\bar{p}_t(p_t|\bar{\eta}_t) = \bar{\eta}_{t0}p_t + \bar{\eta}_{t1}p_{t-1}\)

be our estimate of \(p_{t+1}\) given what we know at time \(t\). The error in this estimate is given by

\(\hat{\varepsilon}_{t+1} = \bar{p}(p_t|\bar{\eta}_t) - p_{t+1}.\) (2.20)

Now let the vector \(\phi_t\) be the vector of explanatory variables in our price process which is given by

\(\phi_t = \begin{pmatrix} p_t \\ p_{t-1} \end{pmatrix}.\)
