
![](img/d287117231c28448f19c5a04242ad440_46_0.png)

Figure 1.14 Simple 2D sample set ($n_X = 20, n_O = 15$) to be classified

Li, and Aronson, 2005)—and quadratic classifiers, which separate classes based on a quadric surface.

All classifiers benefit from the availability of training data. For example, in Figures 1.14, 1.15, 1.16, and 1.17, if the amount of training data were greatly increased, we would have a better means of comparing the deployment accuracy of the two decision boundaries, shown in Figures 1.15 and 1.16. Figure 1.18 provides such a comparison through the addition of 55 more samples, which are considered a validation set. After adding the validation set samples, the loosely fit decision boundary (LFDB) of Figure 1.15 has 87.8% accuracy on the combined training + validation data, slightly but statistically nonsignificantly greater than the 86.7% accuracy on the combined training + validation data observed for the TFDB of Figure 1.16. This is in spite of 100.0% accuracy when using the TFDB on the training set compared to the lower 91.4% accuracy when using the LFDB. Thus, the LFDB performed far better (85.5% accuracy) than the TFDB (78.2% accuracy) on the validation data, and is therefore the boundary of choice for deployment.

![](img/d287117231c28448f19c5a04242ad440_46_1.png)

Figure 1.15 Data sample set of Figure 1.14 with a loose decision boundary

![](img/d287117231c28448f19c5a04242ad440_47_0.png)

Figure 1.16 Data sample set of Figure 1.14 with a tightly fit (overfit?) decision boundary

![](img/d287117231c28448f19c5a04242ad440_47_1.png)

Figure 1.17 Data sample set of Figure 1.14 with the TFDB of Figure 1.16, with the support vector-relevant samples in light gray. In general, overfit decision boundaries will involve a higher than expected number of samples in the support vector

![](img/d287117231c28448f19c5a04242ad440_48_0.png)

Figure 1.18 Data sample set of Figure 1.14 augmented with 30 more X and 25 more O samples ($n_X = 50, n_O = 40$). Here it becomes clear that the decision boundary of Figure 1.15 is most likely as good an approximation of the optimal decision boundary as is that of Figure 1.16. See text for details

Training data is the basis for the weightings used in boosting and the probabilities used in Bayesian classification and HMM classification. Both Bayesian- and HMM-based classifiers select as the assigned class the output with the highest summed probability.

Boosting classifiers such as AdaBoost (Freund and Schapire, 1996; Schapire, 1999) are ensemble classifiers that effectively used the consensus decisions of a (usually large) set of relatively inaccurate classifiers to provide a highly accurate decision. The random forest classifier (Breiman, 2001) is also an ensemble classifier, and it consists of many decision trees. After a large number of decision trees are formed, the most common output is accepted as the classification.

Clustering approaches are also used to create “bottom-up” classifiers; that is, classifiers that are based on aggregating rather than defining boundaries. Figure 1.19 shows a GMM clustering for the data of Figure 1.14, where five clusters are used to represent the “X” class, and four clusters are used to represent the “O” class.

The k-NN classifier is also an aggregation-based classification method. This classifier compares the test sample to the $k$ nearest training samples and assigns the class as the modal neighbor class. Typically, $k$ is in the range $\{1, \dots, 5\}$, and is generally higher when the number of training samples is greater.

A helpful analytical measurement for clustering and for aggregation-based (“bottom-up”) classifiers such as GMMs or simple linear combinations of Gaussian classifiers (Simske, Li, and Aronoff, 2005) is the F-score, which I use as the shorthand for the test statistic of an F-test such as is used in analysis of variance (ANOVA) and other statistical comparisons. The F-score is defined as

```
$$F = \frac{MSE_B}{MSE_W}$$
```

![](img/d287117231c28448f19c5a04242ad440_49_0.png)

**Figure 1.19** Data sample set of Figure 1.14 using a Gaussian mixture model for the classes. Here the number of Gaussians in the class are overfit, five for the X samples and four for the O samples

where MSE$_B$ is the mean-squared error between the clusters and MSE$_W$ is the mean-squared error within the clusters. Since the mean-squared errors are defined by the sum squared errors (SSE) and the degrees of freedom in the data sets, we rewrite the F-score as

```
$$F = \frac{SSE_B/df_B}{SSE_W/df_W}.$$
```

where $df$ are the degrees of freedom, generally 1 less than the members in a group. Next, we consider the values, $V$, of the data set. The mean value of cluster $c$, designated $\mu_c$, is given by

```
$$\mu_c = \frac{\sum_{s=1}^{n(c)} V_{s,c}}{n(c)}.$$
```

Here, $V_{s,c}$ is sample $s$ in cluster $c$. The number of samples in cluster $c$ is $n(c)$ and the total number of clusters is $n_c$. From this, the value of $MSE_W$ is given by the following:

```
$$MSE_W = \frac{\sum_{c=1}^{n_c} \sum_{s=1}^{n(c)} (V_{s,c} - \mu_c)^2}{\sum_{c=1}^{n_c} n(c) - n_c}.$$
```

The value of MSE$_B$ is readily derived as follows:

```
MSE_B = \frac{\sum_{i=1}^{n_c} \sum_{j=i+1}^{n_c} (\mu_i - \mu_j)^2}{n_c(n_c - 1)/2}
```

Using the fact that

```
\sum_{i=1}^{n(c)} (V_{s,c} - \mu_c)^2 = \sum_{i=1}^{n(c)} (V_{s,c}^2 - 2V_{s,c}\mu_c + \mu_c^2) = \sum_{i=1}^{n(c)} V_{s,c}^2 - 2\mu^2 n(c) + \sum_{s=1}^{n(c)} \mu_c^2
= \sum_{i=1}^{n(c)} V_{s,c}^2 - 2\mu^2 n(c) + n(c)\mu_c^2
```

the value of MSE$_B$ is more conveniently written as

```
MSE_B = \frac{\sum_{c=1}^{n_c} (\mu_c - \mu_\mu)^2}{n_c - 1}
```

Here, \(\mu_\mu\) is the mean of the means, which is the mean of all the samples if all of the clusters have the same number of samples, but usually not so if they have different numbers of samples.

In terms of reducing computational overhead, then, MSE$_B$ is

```
MSE_B = \frac{\sum_{c=1}^{n_c} \mu_c^2 - n_c \mu_\mu}{n_c - 1}
```

Similarly, the computations for MSE$_W$ can be reduced to

```
MSE_W = \frac{\sum_{c=1}^{n_c} \sum_{i=1}^{n(c)} V_{s,c}^2 - \sum_{c=1}^{n_c} n(c)\mu_c^2}{\sum_{c=1}^{n_c} n(c) - n_c}
```

We now consider how the ratio of MSE$_B$/MSE$_W$—that is, the F-score—can be used to optimize clustering using a simple example. Consider the simple data set in Figure 1.20, which have two possible clusterings. The dashed lines indicate the three clusters:

- A = {(1, 4), (3, 4), (2, 3)},
- B = {(3, 1), (4, 2), (5, 1)},
- C = {(8, 4), (9, 5), (10, 4)}.

The solid lines indicate two clusters, D = A \(\cup\) B, and C.

![](img/d287117231c28448f19c5a04242ad440_51_0.png)

Figure 1.20 Data set for the F-score clustering example (see text). The dashed lines indicate a three-cluster representation, A, B, and C. The solid lines indicate a two-cluster representation, D = A \(\cup\) B, and C

It is left to the reader to show that $F_{(A,B,C)} = 11.62$ and $F_{(D,C)} = 7.06$. From this, we determine that the three-cluster representation is optimal.

This example, while relatively trivial, illustrates the value of a simple metric—the F-score—to provide very important output—the clusters associated with a data set of any size. The F-score is of huge importance in parallelism by meta-algorithmics, as each of the clusters of data may be analyzed differently based on their different characteristics.

## 1.10 Recognition

Pattern recognition (Tveter, 1998) plays an important role in many intelligent systems, particularly signal processing and image understanding. The brief overview of recognition is placed here since it builds on many of the technologies introduced in earlier sections of this chapter.

Recognition can be considered in two distinct—both important—ways. The first is absolute recognition—wherein an item is categorized as being an object of a certain type, or class. This identification can be performed even if the object has not been observed before; for example, it can be identified based on rules or an intelligent grammar of rules (expert system). The second is an awareness that something observed has been observed before. This relative recognition is often achieved using correlation. Correlation in the broad sense is any measure of dependency of one set of data on another set(s): this means the k-NN classification method is a correlative method, since the sample to be classified best correlates, in a positional sense, with the modal class of its k nearest training samples.

Examples of relative recognition abound in NLP, in which lemmatization, part-of-speech tagging, summarization, keyword generation, and semantic analysis can be used to describe
