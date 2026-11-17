![](bbox=[0.1, 0.08, 0.9, 0.35])

(a) Demographics-dependent disease (b) Demographics- and location-dependent disease

# FIGURE 17.7: Extensions to the simple Bayesian network shown in Figure 17.6.

claim as a multivariate data instance with attributes (g, a, l, d) corresponding to gender, age, location, and disease. Given a data set D of such examples, one can then apply an unsupervised anomaly detection method to assign an anomaly score to each claim.

Proximity-based anomaly detection methods such as the k-nearest neighbor-based anomaly detection, local outlier factor (lof) and many variants thereof have been proposed in the literature to detect such anomalies. Proximity-based methods rely on a similarity kernel (or an equivalent distance metric) that allows comparison of data examples. If all variables in the data vector are continuous, one could employ widely used Euclidean or Mahalanobis Distance, but for nonmetric variables (such as categorical or ordinal) one needs to use appropriate similarity measures [10].

# 17.5.3 Identifying Fraudulent Providers

Given that almost all healthcare fraud is committed through a malicious party acting as a healthcare provider, identifying fraudulent providers is perhaps the most important objective of healthcare fraud detection. Note that the approaches discussed earlier to identify fraudulent claims can be applied to identify fraudulent providers by identifying providers who are generating multiple fraudulent claims. In this part, we will focus on two types of direct methods to identify fraudulent providers. The first class of methods will focus on analyzing provider networks while the second class of methods will be based on analyzing the temporal behavior of providers.

# 17.5.3.1 Analyzing Networks for Identifying Coordinated Frauds

We motivate network-based methods using the following real example.⁶

⁶http://www.npr.org/blogs/health/2014/04/16/303704523/medicare-kept-paying-indicted-sanctioned-doctors