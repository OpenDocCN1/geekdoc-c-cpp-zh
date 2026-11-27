
distance metric more suited to binary values. For example, in the case of a Euclidean distance metric, we would have a distance equation of the form:

```
D(x, n) = \frac{1}{d} \sum_{i=1}^d (x_i - n_i)^2 \quad (21.6)
```

Once this distance metric has been defined, we can create the distance between our new data and all existing points, using the predetermined set of features. We can then sort by the distance metric, choosing only the k smallest values. The classification assignment is then done according to the classification of these k similar, neighbors. Python has built-in functionality for k-nearest neighbor algorithms, most notably in the sklearn package where sklearn.neighbors.KNeighborsClassifier can be used to perform classification via a nearest neighbor algorithm.

The number of neighboring datapoints, k that is used to estimate the output or classification is a model input, or phrased differently, is a model hyperparameter. In the case of k = 1, the new data is classified solely based on the single, nearest observation in the training set. In the case of k > 1, then the new data is classified using multiple observations in the training set. To do this assignment, the modal, or most common classification among the neighbors is used as a classifier. As k is an internal model parameter, or hyperparameter, it is something that can be optimized using cross-validation techniques introduced earlier in the chapter.

In addition to classification, a k-nearest neighbor approach can also be used to estimate a continuous rather than binary or ordinal value. In this case we would use k-nearest neighbor to perform a regression, and the estimated value of the dependent variable would be equal to the average of the values of the dependent variable in its k-nearest neighbors, as indicated below:

```
\hat{y}_{knn} = \frac{1}{k} \sum_{i=1}^m y_i 1_{y_i \in N} \quad (21.7)
```

where k is the number of neighbors and is a model parameter, m is the number of datapoints, and N = {n1, ..., nk} are the set of defined nearest neighbors according to some distance metric such as those described in 21.3.4. Further, k-nearest neighbor algorithms can also be used to detect data anomalies or outliers. In this context, as we discussed in chapter 6, we would look for points with large distances from their neighbors, and examine the data quality of these points.

## 21.4.3 Probit Regression

Probit regression, contrary to the name, is another supervised learning classification technique that can be used to solve problems when the dependent variable is binary. In probit regression, we model the probability that the binary variable is true, or equal to 1. In probit regression, this probability is modeled using the CDF of a standard normal distribution, and is a function of a set of input, explanatory variables. Along these lines let's consider the case where each \(y_i\) can be either 1 or 0. When using probit regression, this is modeled mathematically via the following equation:

```
P(y_i = 1|X_i) = \Phi(X_i^T \beta) \quad (21.8)
P(y_i = 0|X_i) = 1 - \Phi(X_i^T \beta) \quad (21.9)
```

where \(\Phi\) is the cumulative normal distribution, \(X_i\) is a vector of input, explanatory variables, or features, and \(\beta\) is a vector of coefficients that are in fact model parameters.

We could, of course, use other cumulative distribution functions. The salient point is that the CDF is monotone and maps \(\mathbb{R}\) into \([0, 1]\), which is true for any CDF. This means that, for any CDF, it has a natural interpretation as the probability of a binary event occurring. In the next section, we will introduce logistic regression, which is another closely related technique that employs the same approach.

To calibrate a probit regression model, we need to find the coefficients, \(\beta\) that best fit our data. In practice this can be done by maximizing the likelihood of the data given our model parameters, \(\beta\). For a given observation, using the PDF of the Bernoulli distribution we can write this likelihood as:

```
L(\beta|X_i, y_i) = \left( \Phi(X_i^T \beta) \right)^{y_i} \left[ 1 - \Phi(X_i^T \beta) \right]^{1-y_i} \quad (21.10)
```

Assuming that all the observations are independent, we can similarly calculate the likelihood of the entire dataset given a set of model parameters, which can be written as:

```
L(\beta) = \prod_{i=1}^N \left( \Phi(X_i^T \beta) \right)^{y_i} \left[ 1 - \Phi(X_i^T \beta) \right]^{1-y_i} \quad (21.11)
```

It should be emphasized that, if the observations are not independent, then this likelihood function no longer holds. Thus, this is an important assumption of probit regression. That aside, we can maximize this log-likelihood function over the set of possible values for \(\beta\) using the optimization techniques introduced in chapter 9. Readers may also recall that this maximum likelihood approach was presented in chapter 18 in the context of estimated the parameters in a GARCH model.

Mathematically, it is more convenient to work with the log of the likelihood function as it enables us to switch the outer product with a more tractable sum. The log-likelihood for probit regression can then be written as:

```
\log L(\beta) = \sum_{i=1}^N y_i \log \left( \Phi(X_i^T \beta) \right) + (1 - y_i) \log \left[ 1 - \Phi(X_i^T \beta) \right] \quad (21.12)
```

Once we have estimated the set of model parameters, we can then estimate the probability of any new piece of data taking the values \(y_i = 1\) or \(y_i = 0\), respectively. In the next section we explore a close relative of probit regression, logistic regression, wherein we assume that a different function maps the explanatory variables to the probability of the event.

## 21.4.4 Logistic Regression

Like probit regression, logistic regression is another classification technique which can be used to estimate the probability of a binary event. Also like probit regression, logistic regression is a supervised learning technique that requires us to specify a set of explanatory variables, or features, which are then used to estimate the probability of the discrete or binary event. In fact, logistic regression is closely related to probit regression with the subtle difference in the function that we assume computes the probability of the underlying binary event. Logistic regression can also be extended to consider a larger set of discrete events. This is referred to as multinomial logistic regression.

Whereas probit regression uses the CDF for a binary event, logistic regression relies on explanatory variables to the probability of a binary event, logistic regression relies on the logit function for this transformation. This logit function can be written as:

\(\text{logit}(z) = \frac{1}{1 + \exp(-z)}\) (21.13)

It is further assumed that \(z\) is a linear function of the features, \(X_i\), and the model parameters, \(\beta\). That is:

\(z = X^\top \beta\) (21.14)

In logistic regression, the probability that the binary event occurs, that is, the probability that \(y_i = 1\) is simply the logistic function. This means that the probability distribution of \(y_i\) can be characterized by the following equation:

\(P(y_i = 1 | X_i) = \text{logit}(z)\) (21.15)
\(= \frac{1}{1 + \exp(-X^\top \beta)}\) (21.16)
\(P(y_i = 0 | X_i) = 1 - P(y_i = 1 | X_i)\) (21.17)

Notice that this has a similar form to probit regression, with a modified functional form on the right hand side of (21.15). Importantly, however, the logit function inherits the desirable properties that we had in the previous case, most notably that it is defined between 0 and 1 and is a monotonically increasing function of \(X^\top \beta\).

It can be shown that, the probability in 21.15 can be re-written as [98]:

\(\log \left( \frac{Pr(y_i = 1 | X_i)}{1 - Pr(y_i = 1 | X_i)} \right) = X_i^\top \beta\) (21.18)
\(\frac{Pr(y_i = 1 | X_i)}{1 - Pr(y_i = 1 | X_i)} = \exp(X_i^\top \beta)\) (21.19)

Some readers, especially those who play cards or gamble, may recognize the quantity \(\frac{p}{1-p}\) in the equations above as the odds of the event \(y_i = 1\). This means that, a
