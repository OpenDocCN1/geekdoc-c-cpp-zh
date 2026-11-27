
defining feature of logistic regression is that it implies a linear relationship between the features, X, and the log-odds.

Just as we did with probit regression, the coefficient estimates in the context of logistic regression can be estimated using maximum likelihood techniques. As the output variable yi is still assumed to be binary, we can again leverage the PDF of a Bernoulli distribution in order to write the likelihood, and log-likelihood, in terms of the logit function. As before, working with the log-likelihood function will be more convenient. The details of this log-likelihood approach are omitted here and instead left as an exercise for the reader.

In practice, a key feature of logistic regression is its interpretability. Like linear regression, logistic regression has easy to understand coefficients and corresponding t-statistics and p-values that are familiar to statisticians and econometricians. This is a significant advantage of logistic regression as it makes the underlying model easier to understand. In particular, it is easy to gauge the impact of each underlying explanatory variable, discern what the most significant features are and identify whether the variables increase or decrease the probability of the binary event occurring.

Conversely, the assumed relationship between the explanatory variables and the probability, or the log-odds, may be oversimplified and unrealistic in practical applications. In these cases, it may be preferable to leverage a technique such as SVM that is able to incorporate more complex non-linear relationships between the variables. Further, like standard regression techniques, logistic regression is prone to issues with multi-collinearity. As such, unlike some other machine learning techniques it is challenging to use logistic regression in the context of a large set of features that may have high levels of correlation. Additionally, recall that in our maximum likelihood setup we assumed that the observations were independent. In practice, this is often not the case, as we detailed in chapter 18. This could occur because of cross-sectional correlation, or time-series serial correlation. Time series serial correlation in particular, is introduced when using overlapping observations in our model. When using logistic regression, the presence of this type of correlation between the observations violates the underlying model assumptions, and may lead to biased t-statistics and standard errors if not accounted for properly.

While logistic regression is conceptually similar to the standard linear regression techniques that we introduced in chapter 3 as we have relied on throughout the book, there are a few subtle differences in the assumptions in the two approaches. For one, while both assume a linear underlying relationship in the case of logistic regression this linear relationship is with respect to the log odds rather than the explanatory and dependent variables directly. Secondly, while both assume that the observations are independent, linear regression further requires that the observations are identically distributed, in particular meaning that they are homoskedastic. This assumption of homoskedasticity is not required when using logistic regression. Additionally, the assumption of normally distributed residuals in a linear regression framework is not necessary in the context of logistic regression. Notably, however, both logistic and linear regression assume a lack of correlation between the input, explanatory variables. This makes both techniques susceptible to issues associated with multi-collinearity.

### 21.4.5 Support Vector Machines

Support Vector Machines (SVM) is another classification technique that, like probit and logistic regression, can be used to predict which group new observations belong to. For example, SVM can naturally handle classification of binary variables, or those from a discrete, ordinal set. This is done using a set of input features, as it was for the previous techniques. Thus, SVM is another supervised learning technique. It can be thought of as an improvement on the previous techniques, however, in the sense that it allows us to incorporate complex, non-linear relationships into our classifications. As we will see, it is also built on a different type of optimization approach, that is based on a separating hyperplane instead of least squares, making the technique less prone to issues with multi-collinearity and less sensitive to outliers.

In the context of SVM, we again assume we are working with a binary classification, that is, we assume that the output variable, $y_i$ must take one of two values. In this case, however, we now assume that $y_i$ can either be 1 or -1. Ideally, we want to classify the data such that we are able to create a line, or more formally a separating hyperplane such that all values above the line are tagged with $y_i = 1$ and all values below the line are tagged with $y_i = -1$. Note that the choice of $\pm 1$ is made for convenience, as we will see shortly. To see this consider the following illustration of points that have a clear classifying criteria:

![](img/4b80eed2aec45e14a32c7bb728dac10f_654_0.png)

Looking at this visualization, we can see the data clearly separates into two categories based on the single, assumed explanatory feature. SVM works by creating a set of lines, such as the ones shown in the chart, that separate the data. We can see above that there are many possible lines that do this, however, in SVM we want to choose the lines that are the furthest apart, as that will ensure that the classifiers are as far apart as possible.

Mathematically, this optimal line, or separating hyperplane, can be found by solving the following optimization problem:

\(\min_{\beta} \{ ||\beta||^2 | (X_i^T \beta + b) y_i \ge 1 \quad \forall i \} \quad (21.20)\)

where \((X^T \beta + b) y_i\) is a convenient way of writing:

\(\begin{cases} X_i^T \beta + b \ge 1 & y_i = 1 \\ X_i^T \beta + b \le -1 & y_i = -1 \end{cases} \quad (21.21)\)

In this context, new datapoints, \(X_i\), can be classified according to the following criteria:

\(X_i \mapsto \begin{cases} X_i^T \beta + b \ge 1 & \text{Category 1} \\ X_i^T \beta + b \le -1 & \text{Category -1} \\ \text{otherwise} & \text{undecided} \end{cases} \quad (21.22)\)

Said differently, items that are above the line, or hyperplane, will be classified as \(y_i = 1\). Similarly, items that are below will be classified as \(y_i = -1\). Items that appear in between, in contrast, will be those that we do not know how to classify. This criteria meets our primary objective in SVM. That is, we classify data by finding the hyperplanes that separate the data and are furthest apart. We can similarly find the set of vectors \(X_i\) that define the hyperplane in the middle of the gap via the following condition:

\(X_i^T \beta + b = 0 \quad (21.23)\)

Classification using this rule in (21.23) instead of (21.22) would result in a classification of every new piece of data, with no undecided observations. Conversely, it would involve applying classifications to data that we have less confidence in.

Remember that the parameter set, \(\beta\) is defined by the model. That is, we will choose values for \(\beta\) such that the optimization in (21.21) is minimized on a training dataset. Once this process is complete, the parameters, \(\beta\) will be fixed and can then be used to classify new observations. This is analogous to finding the \(\beta\)’s in a regression model that best fit the underlying data. This process in the context of machine learning is referred to as training the model. In other parts of the text, we referred to this analogously as calibration, or estimation of the model parameters.

The vectors at the edges of the gap will be the ones that meet the following criteria:

\(X_i^T \beta + b = \pm 1 \quad (21.24)\)

The data that lie on these edges, or hyperplanes are called support vectors and only they matter to the classification. Importantly, if new data appears that is outside the hyperplanes, it will not change any of the parameters of the SVM. This is a critical differentiating feature between SVM and linear, logistic or probit regression. An important caveat of this is that it makes SVM less prone to outliers, as, provided the outliers aren't on the hyperplane, they do not impact the calculation or model parameters. It is also an important characteristic for efficiency reasons, as it effectively leads to dimensionality reduction in that only a subset of points are used in the calculation.
