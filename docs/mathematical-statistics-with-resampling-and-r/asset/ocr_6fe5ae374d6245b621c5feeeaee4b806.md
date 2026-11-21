and the variance is

$$\text{Var}[\bar{Y}] = (1/n^2) \sum_{j=1}^J n_j \sigma_j^2 = (1/n) \sum_{j=1}^J \lambda_j \sigma_j^2.$$ (11.11)

Comparing Equations 11.10 and 11.11, with a view to Equation 11.9, we see that the variance of the stratified estimate is smaller than that of the unstratified estimate by $(1/N) \sum_j \lambda_j (\mu_j - \mu)^2$. As long as the strata means differ, the stratified estimate has smaller variance.

The standard error for the stratified estimate is obtained by plugging in sample variances $s_j^2$ for $\sigma_j^2$ in Equation 11.11.

Stratification can also be used in delta method situations with similar gains. For example, for a ratio estimate $\bar{Y}/\bar{X}$ for bivariate data, the asymptotic variance in the unstratified case is $\text{Var}[(Y - rX)/(n\mu_X^2)]$, and in the stratified case

$$\text{Var}[\bar{Y}/\bar{X}] \approx \frac{1}{n\mu_X^2} \sum_{j=1}^J \lambda_j \text{Var}_j[Y - rX].$$

Standard errors are obtained by substituting sample estimates where needed. In particular, for $\text{Var}_j[Y - rX]$, we substitute the sample standard deviation values of $\bar{Y}_j - r\bar{X}_j$.

Another option is to bootstrap to obtain standard errors from a stratified sample, drawing separately from each stratum.

# ## 11.5 COMPUTATIONAL ISSUES IN BAYESIAN ANALYSIS

The examples in Chapter 10, involving beta and normal distributions, use conjugate priors. In these cases, the posterior distributions of the parameters are from known distributions and computations of expected values and credible intervals are straightforward, using R or other software packages.

In practice, many applications are too complicated for conjugate priors, or the analyst may have prior knowledge that suggests using another prior. In most nonconjugate applications and in some conjugate applications, closed-form solution are not available, so approximations must be found.

Bayesian calculations typically involve integrals. Recall from Equation 10.11 that the posterior density may be written $p(\theta|x) = (\pi(\theta)f(x|\theta)) / (\int_\Theta \pi(\theta)f(x|\theta)d\theta)$, where $\Theta$ is the set of possible values for $\theta$. The denominator is the normalizing constant. To compute an expected value, say $E_{p(\theta|x)}[\theta]$, requires

$$\int_\Theta \theta p(\theta | x) d\theta = \int_\Theta \theta \pi(\theta) f(x | \theta) d\theta$$