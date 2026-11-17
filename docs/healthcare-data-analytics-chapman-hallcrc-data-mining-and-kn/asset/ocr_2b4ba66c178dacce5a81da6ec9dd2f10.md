it does not specify the form of \(\lambda_0(t)\); in fact, the hazard ratio does not depend on the baseline hazard function; for two individuals, the hazard ratio is

```
\(\frac{\lambda(t, X_1)}{\lambda(t, X_2)} = \frac{\lambda_0(t) exp(X_1 \beta)}{\lambda_0(t) exp(X_2 \beta)} = exp[(X_1 - X_2) \beta].\)
```

Since the hazard ratio is a constant, and all the subjects share the same baseline hazard function, the Cox model is a proportional hazards model. Based on this Cox assumption the survival function is given by

```
\(S(t) = exp(-\Lambda_0(t) exp(X \beta)) = S_0(t)^{exp(X \beta)}\)
```

where \(\Lambda_0(t)\) is the cumulative baseline hazard function, and \(S_0(t) = exp(-\Lambda_0(t))\) is the baseline survival function.

# 10.4.3.2 Estimation of the Regression Parameters

Because the baseline hazard function \(\lambda_0(t)\) in the Cox proportional hazards model is not specified, it is impossible to fit the model using the standard likelihood function. To estimate the coefficients, Cox [77] proposed a partial likelihood that represents the data only depending on the \(\beta\) values. Consider the definition of the hazard function; the probability that an individual with covariate \(X\) fails at time \(t\) conditional on survival until time \(t\) or later can be expressed by \(\lambda(t, X) dt, dt \to 0\). Again, let \(N\) be the number of subjects who have a total number of \(J \le N\) events of interest occurring during the observation period, and \(T_1 < T_2 < ... < T_J\) is the distinct ordered time to the event of interest. Without considering the ties, let \(X_j\) be the corresponding covariate vector for the individual who fails at time \(T_j\), and \(R(T_j)\) be the set of subjects at time \(T_j\). Thus, conditional on the fact that the event occurs at \(T_j\), the probability of the individual's corresponding covariate is \(X_j\) can be formulated as

```
\(\frac{\lambda(T_j, X_j) dt}{\sum_{i \in R_j} \lambda(T_j, X_i) dt}\)
```

and the partial likelihood is the product of this probability; referring to the Cox assumption and the existence of the censoring, the definition of the partial likelihood is given by

```
\(L(\beta) = \prod_{j=1}^N \left[ \frac{exp(X_j \beta)}{\sum_{i \in R_j} exp(X_i \beta)} \right]^{\delta_j}\)
```

It should be noted here \(j=1, 2, ..., N\); if \(\delta_j = 1\), the \(j\)th term in the product is the conditional probability; otherwise, when \(\delta_j = 0\), the corresponding term is 1 and has no effect on the result. The estimated coefficient vector \(\hat{\beta}\) can be calculated by maximizing this partial likelihood; to achieve more time efficiency, it is usually equivalently estimated by minimizing the negative log-partial likelihood

```
\(LL(\beta) = \sum_{j=1}^N \delta_j \{ X_j \beta - log [\sum_{i \in R_j} exp(X_i \beta)] \}.\)
```

# 10.4.3.3 Penalized Cox Models

Currently, with the development of medical procedures and detection methods, medical records tend to have more features than ever before. In some cases, the number of features (\(P\)) is almost equivalent to or even larger than the number of subjects (\(N\)); building the prediction model with all the features might provide inaccurate results because of the overfitting issues [78]. The primary motivation of using sparsity-inducing norms is that in high dimensions, it becomes appropriate to