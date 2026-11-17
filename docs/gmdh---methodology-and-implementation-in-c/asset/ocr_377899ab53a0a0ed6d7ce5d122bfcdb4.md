the data sample which have not been used for the estimation of coefficients.

There are several popular criteria:

+   - Criterion of regularity (CR) — least squares of a model of sample B.
+   - Criterion of unbiasedness — sum of the CR value and a special CR for which A is B and B is A. The ratio of sample lengths must be 1:1, i.e., the size of A must be the same as the size of B.

If a criterion does not define the number of observations for an external dataset then the problem of a data dividing ratio appears because the forecasting abilities of the identified model are highly dependent on the dividing ratio.

Table 1.1 shows some data mining functions and more appropriate self-organizing (inductive) modeling algorithms and deductive algorithms for addressing these functions. As can be observed, there are mainly three variants of GMDH needed to address most functions of data mining. Consequently, it is easier to design a unified system for variant data mining functions based on GMDH.

# Table 1.1 Algorithms for self-organizing modeling.

| Data mining functions | GMDH algorithms | Deductive algorithms |
| :--- | :--- | :--- |
| Classification | GMDH, AC | Decision trees (C4.5, etc); Neural networks; k-NN; Naive Bayes; SVM |
| Clustering | AC¹, OCA¹ | k-means; Spectral clustering: ISODATA |
| Modeling (prediction) | GMDH | CART (classification and regression tree); Regression; Bayesian Belief Networks (BBN); Bayesian Partition model (BPM); Bayesian MARS model; Bayesian multivariate linear splines (BMLS); Bayesian Radial Basis (RBF) |
| Time series forecasting | AC, GMDH | CART; Regression; Bayesian versions (as above) |
| Sequential patterns | AC | |