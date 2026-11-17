It should be noticed that the $X$ here is different from the definition above; here it is an $N \times (p+1)$ matrix where a unit column vector is added to the left of the original input matrix $X$, and correspondingly, the coefficient vector is $\beta' = (\alpha, \beta_1, \beta_2, ..., \beta_p)$. The partial derivative of the $RSS(\beta)$ is

$$\frac{\partial RSS}{\partial \beta} = -2X^T Y + 2(X^T X)\beta,$$ (10.4)

By letting Equation 10.4 equal 0 we will get the estimated parameter to be

$$\hat{\beta} = (X^T X)^{-1} X^T Y.$$ (10.5)

For computational efficiency, usually the input covariant matrix $X$ is normalized during pre-processing, hence $X^T X = I$ and the estimated coefficient vector can be simplified as $\hat{\beta} = X^T Y$.

# 10.2.2 Generalized Additive Model

To model the continuous outcomes in regression, the popular choice is to use the generalized additive model (GAM) [13], which is a linear combination of smooth functions. It can be viewed as a variant of linear regression that can handle nonlinear distribution. In GAM, for individual $X_i$, the continuous outcome $y_i$ can be estimated by:

$$\hat{y}_i = \alpha + f_1(x_{i1}) + f_2(x_{i2}) + \cdots + f_p(x_{ip}),$$ (10.6)

where $f_i(\cdot), i = 1, 2, ..., p$ is a set of smooth functions, and $p$ is the number of features.

Initially, the GAM was learned using the backfitting algorithm that was introduced in 1985 by Leo Breiman and Jerome Friedman [14]. It is an iterative method that can handle a wide variety of smooth functions; however, the termination criterion of the iterations is difficult to choose, and it almost always suffers from overfitting. An alternative method of GAM estimation is using the semi-parametric smoothing function and fit the model by penalized regression splines. More details about these models can be found in [15].

# 10.2.3 Logistic Regression

Logistic Regression is one of the most popular binary classification methods which is widely adopted for clinical prediction tasks [4, 16, 17]. Rather than directly predicting the output via a linear combination of features, it assumes that there is a linear relationship between the features and the log-odds of the probabilities. For simplicity, let us consider a two-class scenario with $N$-samples. For a certain individual $X_i = (x_{i0}, x_{i1}, x_{i2}, ..., x_{ip})$, the observed output $y_i$ can be labeled as either 0 or 1; the formulation of the logistic regression is

$$log \frac{Pr(y_i = 1|X_i)}{Pr(y_i = 0|X_i)} = \sum_{l=0}^p x_{il} \beta_k = X_i \beta.$$ (10.7)

Here, $x_{i0} = 1$ and $\beta_0$ is the intercept. Consider the fact that in a two-class classification $Pr(y_i = 1|X_i) + Pr(y_i = 0|X_i) = 1$; thus, from Equation (10.7), we have

$$Pr(y_i = 1|X_i) = \frac{exp(X_i \beta)}{1 + exp(X_i \beta)}.$$ (10.8)

The parameter estimation in logistic regression models is usually done by maximizing the likelihood function. The joint conditional probability of all $N$ samples in the training data is

$$Pr(y = y_1|X_1) \cdot Pr(y = y_2|X_2) \cdot ... \cdot Pr(y = y_N|X_N) = \prod_{i=1}^N Pr(y = y_i|X_i),$$ (10.9)