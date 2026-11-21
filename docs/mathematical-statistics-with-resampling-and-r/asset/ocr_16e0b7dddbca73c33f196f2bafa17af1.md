# 11.7.2 Importance Sampling in Bayesian Applications

Now turn back to Bayesian applications. For importance sampling in a Bayesian context, we consider the posterior density for some parameter \(\theta\),

\(p(\theta|x) = \frac{\pi(\theta)L(\theta)}{\int \pi(\theta)L(\theta)d\theta}.\)

where \(L(\theta)\) is the likelihood. The target distribution is \(p(\theta|x)\). To compute the expected value of any function \(h\) of \(\theta\), we estimate

\(\text{E}[h(\theta)|x] = \frac{\int h(\theta)\pi(\theta)L(\theta)d\theta}{\int \pi(\theta)L(\theta)d\theta} (11.25)\)
\(= \frac{\int h(\theta)w(\theta)g(\theta)d\theta}{\int w(\theta)g(\theta)d\theta}. (11.26)\)

where

\(w(\theta) = \frac{\pi(\theta)L(\theta)}{g(\theta)}.\)

This \(w\) is not equal to the ratio of the target divided by the design distribution, \(p(\theta|x)/g(\theta)\), because it is missing a normalizing constant; that constant cancels out.

We can view Equation 11.25 as a ratio of two classical importance sampling estimates or as a single ratio importance sampling estimate. In either case we draw \(\theta_1, \theta_2, \dots, \theta_N\) from \(g\) and obtain the weighted empirical distribution with weights \(w_i / \sum_{j=1}^N w_j\). The corresponding estimate of the mean of \(h(\theta)\) is

\(\hat{\text{E}}[h(\theta)|x] = \bar{Y}/\bar{w},\)

where \(Y = hw\).

# **Example 11.9**

Return to Example 10.3 (Jon Stewart), to the "Bayesian A" analysis with a flat (uniform) prior, n = 200 and x = 104. Suppose that we did not know about conjugate families and we use importance sampling with observations drawn from the uniform distribution. In this case, the prior \(\pi(\theta)\) and design distribution g are both uniform and the posterior and w are both proportional to the likelihood \(L(\theta) = \theta^{110}(1-\theta)^{90}\). The likelihood is quite close to 0 outside a narrow range around 110/200 (Figure 11.9a). Figure 11.9b shows the corresponding weighted empirical cdf. Most of the observations are almost wasted, with weights almost zero. We use a small N = 180 in this example, so the jumps in the empirical cdf are visible, but in practice N would be much larger, say N = 10^5.

We should be able to find a better design distribution than the uniform, one that is shaped more like the posterior, resulting in more even weights. The shape of L in Figure 11.9a appears approximately normal, and the posterior has the same shape as L here.

Furthermore, in practice, posterior distributions are often approximately normal when sample sizes are large, so we will consider a normal distribution. We will find