We omit the details of these methods in this text, and in practice these algorithms can be taken as given, however, they are documented in [95] for those interested.

Once we have standard normal random numbers, we can transform them to be normally distributed with an arbitrary mean, \(\mu\) and variance, \(\sigma^2\) using the following well-known equation:

\(X = \mu + \sigma Z\) (10.21)

where \(Z \sim \mathcal{N}(0,1)\) and therefore, \(X \sim \mathcal{N}(\mu, \sigma)\)

At this point we know how to generate uncorrelated standard normals. This helps us to generate a full path of \(dW\)’s as each increment is independent. It does not help us simulate the path of multiple correlated assets. This naturally arises in stochastic volatility models that are defined by two correlated Brownian motions for the asset and its volatility. It will also arise for any simulation based on more than one underlying asset. As a result, in addition to being able to generate random normal samples with a given mean and variance, we also will need to be able to generate samples from a multi-variate normal distribution. That is, we need to be able to generate correlated random normals. In order to do this, we need to know how to transform (10.21), into a series of correlated random variables that follow a joint normal distribution.

To see how this can be accomplished, let’s consider the two dimensional case. That is, let’s start with the case of drawing two correlated normals with means \(\mu_1\) and \(\mu_2\), variances \(\sigma_1^2\) and \(\sigma_2^2\) and correlation \(\rho\). The first step in doing this, is to generate two uncorrelated random normals, \(Z_1\) and \(Z_2\) using (10.21). We then need to transform these two samples so that they are correlated using correlation coefficient \(\rho\).

For the first sample, we can simply generate as we did before, that is:

\(X_1 = \mu_1 + \sigma_1 Z_1\) (10.22)

where \(Z_1 \sim \mathcal{N}(0,1)\).

For the second sample, we cannot simply use \(Z_2\) otherwise the normals would be uncorrelated. Instead, we can create our second sample as part of \(Z_1\) and part of \(Z_2\). In particular, if we select \(X_2\) such that [84]:

\(X_2 = \mu_2 + \sigma_2 \left( \rho Z_1 + \sqrt{1 - \rho^2} Z_2 \right)\) (10.23)

then we can see that \(X_2\) has the desired mean and variance properties, as well as the appropriate correlation to \(X_1\). Consequently, bi-variate normal random numbers with arbitrary means, variances and correlation can be created using (10.22) and (10.23). This approach can be generalized to \(N\) correlated random numbers using the following formulas:

\(X = \mu + \sqrt{\Sigma} Z\) (10.24)