
| Group | Number of Deaths | Number of Survival | Total |
|---|---|---|---|
| 0 | $d_{0j}$ | $r_{0j} - d_{0j}$ | $r_{0j}$ |
| 1 | $d_{1j}$ | $r_{1j} - d_{1j}$ | $r_{1j}$ |
| Total | $d_j$ | $r_j - d_j$ | $r_j$ |

the expectation of $d_{1j}$ is

$$E(d_{1j}) = r_{1j} \frac{d_j}{r_j}, \quad (10.38)$$

and the variance of $d_{1j}$ is

$$Var(d_{1j}) = \left[ r_{1j} \frac{d_j}{r_j} (1 - \frac{d_j}{r_j}) \right] \frac{r_j - r_{1j}}{r_j - 1} = \frac{r_{1j} r_{0j} d_j (r_j - d_j)}{r_j^2 (r_j - 1)}. \quad (10.39)$$

The ratio is approximately distributed as a chi-square with one degree of freedom [74], and hence, for all $J$ ordered distinct death times, the ratio is

$$X^2 = \frac{[\sum_{j=1}^J (d_{1j} - E(d_{1j}))]^2}{\sum_{j=1}^J Var(d_{1j})}. \quad (10.40)$$

Besides this Mantel-Haenszel test, there are also some nonparametric methods that have been used to compare the survival difference. In 1965, Gehan [75] proposed a generalized Wilcoxon test that is an extension of the Wilcoxon test of censored data. Later, Peto and Peto [76] suggested another version of the generalized Wilcoxon test. These nonparametric methods are less efficient than parametric methods when the baseline distributions of survival times are known and more efficient when no suitable theoretical distributions are known.

## 10.4.3 Cox Proportional Hazards Model

The Cox proportional hazards model [77] is the most commonly used model in survival analysis. Unlike parametric methods, this model does not require knowledge of the underlying distribution, but the attributes are assumed based on an exponential influence on the output. The baseline hazard function in this model can be an arbitrary nonnegative function, but the baseline hazard functions of different individuals are assumed to be the same. The estimation and hypothesis testing of parameters in the model can be calculated by minimizing the negative partial likelihood function rather than the ordinary likelihood function.

### 10.4.3.1 The Basic Cox Model

Let $N$ be the number of subjects in the survival analysis, and as mentioned in Section 10.4.1, each of the individuals can be represented by a triple of variables $(X, Z, \delta)$. Considering an individual specific hazard function $\lambda(t, X_i)$ in the Cox model, the proportional hazards assumption is

$$
\lambda(t, X_i) = \lambda_0(t) \exp(X_i \beta), \quad (10.41)
$$

for $i = 1, 2, ..., N$, where the $\lambda_0(t)$ is the *baseline hazard function*, which can be an arbitrary non-negative function of time, $X_i = (x_{i1}, x_{i2}, ..., x_{ip})$ is the corresponding covariate vector for individual $i$, and $\beta^T = (\beta_1, \beta_2, ..., \beta_p)$ is the coefficient vector. The Cox model is a semiparametric model since it does not specify the form of \(\lambda_0(t)\); in fact, the hazard ratio does not depend on the baseline hazard function; for two individuals, the hazard ratio is

$$
\frac{\lambda(t, X_1)}{\lambda(t, X_2)} = \frac{\lambda_0(t) \exp(X_1 \beta)}{\lambda_0(t) \exp(X_2 \beta)} = \exp[(X_1 - X_2) \beta].
$$

Since the hazard ratio is a constant, and all the subjects share the same baseline hazard function, the Cox model is a proportional hazards model. Based on this Cox assumption the survival function is given by

$$
S(t) = \exp(-\Lambda_0(t) \exp(X \beta)) = S_0(t)^{\exp(X \beta)}
$$

where \(\Lambda_0(t)\) is the cumulative baseline hazard function, and \(S_0(t) = \exp(-\Lambda_0(t))\) is the baseline survival function.

### 10.4.3.2 Estimation of the Regression Parameters

Because the baseline hazard function \(\lambda_0(t)\) in the Cox proportional hazards model is not specified, it is impossible to fit the model using the standard likelihood function. To estimate the coefficients, Cox [77] proposed a partial likelihood that represents the data only depending on the \(\beta\) values. Consider the definition of the hazard function; the probability that an individual with covariate \(X\) fails at time \(t\) conditional on survival until time \(t\) or later can be expressed by \(\lambda(t, X) dt, dt \to 0\). Again, let \(N\) be the number of subjects who have a total number of \(J \le N\) events of interest occurring during the observation period, and \(T_1 < T_2 < ... < T_J\) is the distinct ordered time to the event of interest. Without considering the ties, let \(X_j\) be the corresponding covariate vector for the individual who fails at time \(T_j\), and \(R(T_j)\) be the set of subjects at time \(T_j\). Thus, conditional on the fact that the event occurs at \(T_j\), the probability of the individual's corresponding covariate is \(X_j\) can be formulated as

$$
\frac{\lambda(T_j, X_j) dt}{\sum_{i \in R_j} \lambda(T_j, X_i) dt}
$$

and the partial likelihood is the product of this probability; referring to the Cox assumption and the existence of the censoring, the definition of the partial likelihood is given by

$$
L(\beta) = \prod_{j=1}^N \left[ \frac{\exp(X_j \beta)}{\sum_{i \in R_j} \exp(X_i \beta)} \right]^{\delta_j}
$$

It should be noted here \(j=1, 2, ..., N\); if \(\delta_j = 1\), the \(j\)th term in the product is the conditional probability; otherwise, when \(\delta_j = 0\), the corresponding term is 1 and has no effect on the result. The estimated coefficient vector \(\hat{\beta}\) can be calculated by maximizing this partial likelihood; to achieve more time efficiency, it is usually equivalently estimated by minimizing the negative log-partial likelihood

$$
LL(\beta) = \sum_{j=1}^N \delta_j \{ X_j \beta - \log [\sum_{i \in R_j} \exp(X_i \beta)] \}.
$$

### 10.4.3.3 Penalized Cox Models

Currently, with the development of medical procedures and detection methods, medical records tend to have more features than ever before. In some cases, the number of features (\(P\)) is almost equivalent to or even larger than the number of subjects (\(N\)); building the prediction model with all the features might provide inaccurate results because of the overfitting issues [78]. The primary motivation of using sparsity-inducing norms is that in high dimensions, it becomes appropriate to proceed under the assumption that most of the attributes are not significant, and it can be used to identify the vital features in prediction [60]. In biomedical data analysis the sparsity-inducing norms are also widely used to penalize the loss function of a prediction [61]. Consider the $L_p$ norm penalty; the smaller the value of $p$ that is chosen, the sparser the solution, but when $0 \le p \le 1$, the penalty is not convex, and the solution is difficult and often impossible to obtain. Commonly, the penalized methods have also been used to do feature selection in the scenarios when $N > P$. We will now introduce three commonly used penalty functions and their applications in the Cox proportional hazards model.

Lasso [79] is a $L_1$ norm penalty that can select at most $K = \min(N, P)$ features while estimating the regression coefficient. In [80], the Lasso penalty was used along with the log-partial likelihood to obtain the Cox-Lasso algorithm.

$$
\hat{\beta}_{lasso} = \min_{\beta} \{ -\frac{2}{N} \sum_{j=1}^N \delta_j X_j \beta - \delta_j \log(\sum_{i \in R_j} e^{X_i \beta}) + \lambda \sum_{p=1}^P |\beta_p| \} \quad (10.47)
$$

Elastic Net, which is a combination of the $L_1$ and squared $L_2$ norm penalties, has the potential to obtain both sparsity and handle correlated feature spaces [81]. The Cox-Elastic Net method was proposed by Noah Simon et al. [82] wherein the Elastic Net penalty term was introduced into the log-partial likelihood function

$$
\hat{\beta}_{elastic net} = \min_{\beta} \{ -\frac{2}{N} [\sum_{j=1}^N \delta_j X_j \beta - \delta_j \log(\sum_{i \in R_j} e^{X_i \beta})] + \lambda [\alpha \sum_{p=1}^P |\beta_p| + \frac{1}{2} (1 - \alpha) \sum_{p=1}^P \beta_p^2] \} \quad (10.48)
$$

where $0 \le \alpha \le 1$. Different from Cox-Lasso, Cox-Elastic Net can select more than $N$ features if $N \le P$.

Ridge regression was originally proposed by Hoerl and Kennard [83] and introduced to the Cox regression by Verweij and Van Houwelingen [84]. It is a $L_2$ norm regularization that tends to select all the correlated variables and shrink their values towards each other. The regression parameters of Cox-Ridge can be estimated by

$$
\hat{\beta}_{ridge} = \min_{\beta} \{ -\frac{2}{N} \sum_{j=1}^N \delta_j X_j \beta - \delta_j \log(\sum_{i \in R_j} e^{X_i \beta}) + \frac{\lambda}{2} \sum_{p=1}^P \beta_p^2 \}. \quad (10.49)
$$

Among three equations (10.47), (10.48), and (10.49), $\lambda \ge 0$ is used to adjust the influence introduced by the penalty term. The performance of these penalized estimators significantly depends on $\lambda$, and the optimal $\lambda_{opt}$ can be chosen via cross-validation. Also, few other penalties based on kernel and graph-based similarities have been recently proposed to tackle the inherent correlations within the variables in the context of the Cox proportional hazards model [85].

## 10.4.4 Survival Trees

Survival trees are one form of classification and regression trees that are tailored to handle censored data. The basic intuition behind the tree models is to recursively partition the data based on a particular splitting criterion, and the objects that belong to the same node are similar to each other based on the event of interest. The earliest attempt at using tree structure analysis for survival data was made in [86].
