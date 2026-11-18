pose B and all features of pose A, only the feature point of pose A corresponding to maximum similarity is used. In the same way, only the feature point of pose B corresponding to maximum similarity is exploited.

# ## 2.2 Classification

This classification utilizes a Bayesian classifier based on Gaussian Mixture Models (GMM). GMM are statistical modeling methods while a model is defined as a mixture of certain numbers of Gaussian functions for the feature vectors extracted from a person's face image. For each person, one GMM is utilized: it is a representative of the distribution of training feature vectors for that particular person's face. The likelihood of a Gaussian distribution is shown as Equation (2).

```
G(x_i; \mu_i, \Sigma_i) = \frac{1}{\sqrt{(2\pi)^d |\Sigma|}} exp \left[ -\frac{1}{2} (x - \mu)^T \Sigma^{-1} (x - \mu) \right] \tag{2}
```

where x is one of the SURF features; \mu is the mean; \Sigma is the covariance matrix of the Gaussian distribution; d is the dimension of x. GMM, based on single Gaussian distribution, is defined as Equation (3).

```
p(x; \lambda) = \sum_{i=1}^M \alpha_i \cdot G(x_i; \mu_i, \Sigma_i) \tag{3}
```

where M is the mixture number, \lambda = \{ \mu_i, \Sigma_i, \alpha_i \}_{i=1}^M, \alpha_i satisfying \sum_{i=1}^M \alpha_i = 1 is weight for the i^{th} Gaussian component.

In general, the Expectation-Maximization (EM) algorithm [14] is a well-known maximum likelihood algorithm for fitting a mixture model to a set of training data. EM algorithm can be used to estimate the parameters in GMM. The recognizer calculates the probability density function (pdf) of Equation (3) for all people who are in the system. Then, it recognizes the input person h* to the person who has the maximum pdf. In general, the likelihood score in testing phase is computed by taking a summation over total local probabilities. The maximum log-likelihood is obtained by Equation (4) and the identity can be determined.

```
h^* = arg max_h \left( \sum_{j=1}^J log p(x_j; \lambda_h) \right) \tag{4}
```

where h* is the recognized identity, J is the total number of SURF feature points, \lambda_h is the GMM model parameter for each person, and log p(x_j; \lambda_h) denotes a log-likelihood of SURF feature x_j. However, the multi-pose problem may cause noise which would cause misclassification. To solve the above problem, we select top 10% maximum log-likelihoods for each person in maximum log-likelihood function.