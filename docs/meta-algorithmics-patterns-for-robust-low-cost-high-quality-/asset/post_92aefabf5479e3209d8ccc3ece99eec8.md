
it simply works with an “intelligence” that is not immediately obvious. The distinction is not particularly important other than to allow me to collect some thoughts on these broad topics in a (relatively) structured manner.

For this machine learning overview, I primarily consulted Bishop (2006), Hastie, Tibshirani, and Friedman (2009), and Marsland (2009). While there are many other texts on machine learning, the combination of these three was apparently deep and deep. In providing different foci, they were just the right balance between rigor and heuristics, and I refer the reader to these books for a far more in-depth coverage of these topics than I can provide in this section. Additional background texts consulted, which helped frame the development of machine and artificial intelligence in the decade leading up to support vector and ensemble methods, included Fogel (1995), Goldberg (1989), Leondes (1998), and Vetter (1998); these provided rich context for the more current state of machine intelligence and also highlighted for me the need for parallel and other hybrid methods.

## 1.6.1 Regression and Entropy

Regression is perhaps the simplest form of machine intelligence. Linear regression is often the introduction to least squares error, since this is the most common choice of loss function in regression (since least squares estimates have the smallest variance among all linear unbiased estimates). Introductory statistics courses teach the student how to perform linear regression and in so doing determine a least squares best fit model that is described in its entirety by the {slope, intercept}, or \(\{\beta_1, \beta_0\}\). This fits precisely one definition of machine learning by the above: a readily interpretable, visible set of coefficients. The machine has learned that

\(\hat{y} = \beta_0 + \beta_1 X.\)

That is, the dependent variable y, as well as its estimate \(\hat{y}\), is predicted by the independent variable X using only the model coefficients.

One of the more interesting applications of regression is in determining the complexity of the overall data. I define complexity here by the combination of the order of the regression, the residual variability determined by \(1.0 - r^2\), and the entropy of the residual variability. Table 1.1 illustrates the residual variability as a ratio of the initial variability and the entropy of the residuals, \(\Delta y = |y - \hat{y}|\), for first-, second-, and third-order regression models of two sets of data, Input Spaces A and B.

Table 1.1 Residual variability as a percentage of the original variability and entropy, \(H(\Delta y)\), of the residual variability determined from \(H(\Delta y) = -\sum p(\Delta y) \ln p(\Delta y)\) in \(p(\Delta y)\), where \(p(\Delta y)\) are computed on a histogram of 100 bins (maximum entropy = 4.605)

| Order of Regression | Input Space A | | Input Space B | |
|---|---|---|---|---|
| | Residual Variability | Residual Entropy | Residual Variability | Residual Entropy |
| 1 | 0.432 | 2.377 | 0.345 | 2.561 |
| 2 | 0.167 | 3.398 | 0.156 | 2.856 |
| 3 | 0.055 | 4.101 | 0.087 | 3.019 |

The entropy for Table 1.1 is taken for 1% subranges of the overall range of X. The entropy is computed from

\(H(\Delta y) = - \sum p(\Delta y) \ln p(\Delta y)\),

where the maximum entropy is, therefore, \(-\ln(0.01) = 4.605\). For Input Space A, the residual variability decreases as the order of regression increases. The entropy increases significantly, as well. These data indicate that much of the variability in the data is explained by a third-order regression: only 5.5% of the variability remains and the remaining error values have high entropy.

For Input Space B, however, the residual variability drops less, to 8.7% after a third-order fit. The entropy also does not increase significantly from second- to third-order best fit, indicating that there is still structure (i.e., a fourth-order or higher fit is appropriate) in the residual error values. Interpreting the data in Table 1.1 in this way is appropriate, since the simple first-, second-, or third-order regression models are a linear combination of fixed basis functions. Since reduced entropy indicates nonrandom structure remains in the data, it indicates that the regression model does not contain sufficient dimensionality, or else that a different model for the regression is needed altogether. This latter possibility is important, as it may mean we need to rethink the approach taken and instead use, for example, a support vector machine (SVM) with a kernel to transform the input space into one in which simpler regression models suffice.

Regardless, this simple example illustrates an important connection between regression and other intelligent system operations, such as classification (Section 1.9) or alternative models (Section 1.7). For example, one may conclude that Input Space A represents a third-order data set, and so gears its classification model accordingly. Input Space B, on the other hand, will require a more complicated classification model. This type of upfront data analysis is critical to any of the three forms of parallelism that are the main topic of this book.

## 1.6.2 SVMs and Kernels

SVMs are two-class, or “binary,” classifiers that are designed to provide simplified decision boundaries between the two classes. Support vectors create boundaries for which the margin between the two classes is maximized, creating what is termed optimal separation. It is obvious that such an approach is highly sensitive to noise for small— and medium-sized data sets, since the only relevant subset of input data—the support vectors—are used to define the boundary and its margin, or spacing to either side of the decision boundary. An example of a support vector for a two-dimensional (2D), two-class data set is given in Figure 1.3.

SVMs (Cortes and Vapnik, 1995; Vapnik, 1995) focus on transforming the input space into a higher-dimensionality, in which a linear decision boundary is crafted. There is art, and mathematical prowess, involved in creating a decision boundary, analogous to the creation of classification manifolds, as in Belkin and Niyogi (2003), Grimes and Donoho (2005), and elsewhere. As noted in Bishop (2006), direct solution of the optimization problem created by the search for an optimum margin is highly complex, and some classification engineers may prefer genetic, near-exhaustive, and/or artificial neural network (ANN) approaches to the

![](img/d287117231c28448f19c5a04242ad440_23_0.png)

**Figure 1.3** Example decision boundary (solid line) with margin to either side (dotted lines) as defined by the support vector (filled circles and diamond). The margin is the maximum width possible for the given data set in which classification errors are entirely eliminated (all circles at least one margin above the decision boundary, and all diamonds at least one margin below the decision boundary)

mathematically precise approach. However, some of this complexity is obviated by reducing the SVM optimization equation to what is known as the canonical representation of the decision hyperplane. This means the optimization is now recrafted as a familiar quadratic programming problem—a second-order function is optimized subject to a set of first-order inequality constraints.

The relationship between an SVM and regression models, such as described in the previous section, is subtle, as shall be illustrated in the next few paragraphs. The SVM is designed to maximize the margin of the decision boundary, as shown in Figure 1.3. As the size of the two populations increases, however, the percentage of points in each population that are being considered in forming the support vector drops. This is analogous to the much lower surface area to volume ratio of, say, an elephant in comparison to a mouse. It is clear that the margin can be optimized, but does that mean that it should? The answer to this somewhat troubling, but very important, classification question is, of course, “it depends.”

To address this, I will push the SVM ramifications in another direction, trying to connect the decision boundary to regression and principal component analysis. Let us suppose that the margins around the decision boundary define a range of acceptable decision boundary slopes. This is shown in Figure 1.4 for the support vector introduced in Figure 1.3.

Figure 1.4 illustrates one means of using all of the samples in both of the classes to define the optimal decision boundary, and not just the support vectors. The decision boundary is allowed to be redefined such that none of the samples defining the support vector are misclassified, even though the slope of the decision boundary may change. The perpendiculars to the range limits of this new decision boundary are also shown.

In order to connect the range from line C to line D in Figure 1.4, a linear transformation of the data in Figures 1.3 and 1.4 is performed. In Figure 1.5, this transformation is performed by elongating the input space in a direction perpendicular to the original decision boundary. This
