its variance obtained from the ith synthetic dataset. Then, valid inferences on Q can be obtained as follows:

```
\(\bar{q}_K = \sum_{i=1}^K q_i / K\)
\(T_s = (1 + \frac{1}{K})b_K - \bar{v}_K\)
```

where \(b_K = \sum_{i=1}^K (q_i - \bar{q}_K)^2 / (K - 1)\) and \(\bar{v}_K = \sum_{i=1}^K v_i / K\). These two quantities \(\bar{q}_K\) and \(T_s\) estimate the original Q and the variance from sampling.

For our Texas inpatient example, we fit simple imputation models based on linear regression. Note that, in theory, multiple imputation for fully/partially synthetic data requires sampling from predictive posterior distributions, and our approach can be viewed as a pseudo-multiple imputation implementation.3 We build two regression models for length of stay and total charges, respectively. The other three variables—sex, payment source, and address—are categorical variables, and can also be modeled using generalized linear models, but we skip the process since (1) the goodness of fit of the fitted generalized linear models are poorly measured, and (2) these three variables are already k-anonymized. Specifically, for the two numeric variables, we build regression models as follows:

```
length of stay ~ sex + payment source + city + total charges
total charges ~ sex + payment source + city + length of stay (los)
```

We estimate regression coefficients and residual variances shown in Table 15.2 (length of stay) and Table 15.3 (total charges). As can be seen, the length of stay variable is primarily determined by the total charges variable, and vice versa. Interestingly, the total charges is slightly affected by the city variable e.g., see, the coefficients of cityDesoto and cityPlano. Male infants generally cost more, since many of them receive circumcision. Figure 15.8 shows the goodness of fit of the regression models: the fitted values (y-axis) and the original values (x-axis). From the fitted data, synthetic data can be obtained by adding Gaussian noise with the estimated residual variances.

# 15.3.3 PeGS: Perturbed Gibbs Sampler

The two competing requirements for public use data also apply to synthetic data disclosure. Synthetic data need to be accurate enough to answer relevant statistical queries without revealing private information to third parties. Statistical properties of synthetic data are primarily determined by imputation models [45], and models that are too accurate tend to leak private information [1].

The disclosure risks of multiply imputed synthetic datasets are typically measured after synthetic datasets are generated, i.e., using post hoc risk analysis. Multiple imputation is a general imputation methodology, and the choice of posterior model is usually up to statisticians. This flexibility makes it difficult to apply and analyze rigorous privacy measures, such as differential and l-diversity, in a unified framework. Park and Ghosh (2014) were able to address this limitation by deriving the relationship between the amount of Laplace smoothing and privacy measures (\(\epsilon\) in differential privacy and 1/m-diversity) using a simple non-parametric model. They then directly incorporated these privacy measures in the synthesizing process, guaranteeing the desired level of privacy for synthetic data.

The resulting Perturbed Gibbs Sampler (PeGS) is a practical multidimensional categorical data synthesizer that satisfies \(\epsilon\)-differential privacy. It can handle multidimensional data that are not practical to be represented as contingency tables. In our example, to sample from a multi-dimensional