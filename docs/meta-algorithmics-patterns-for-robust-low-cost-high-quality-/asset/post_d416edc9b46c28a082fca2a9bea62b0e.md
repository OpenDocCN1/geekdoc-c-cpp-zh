
engines may provide only a ranked set with no confidence values, others may provide actual probabilities, and still others may provide relative confidence values. Output space transformation may be used to create similar relative behavior among the engines, but more importantly it is used to create better behavior of the engines in combination for a particular meta-algorithmic pattern. Thus, output space transformation will typically provide a different approach for each meta-algorithmic pattern in which it is deployed.

Expert decisioners are used to internalize domain expertise in a pattern. The domain expertise may be a set of allowed ranges or other constraints, co-occurrences of specific data or patterns of data, or ratios of data. One important aspect of expert decisioners is that they can be introduced into a system even when there is no training data available. For example, the occurrence of the word “Feuerstelle” in an invoice may be used to make the decision that the document is in German, which then simplifies the downstream task of determining the company that created the invoice.

Finally, a thresholding approach compares the confidence in a first result to a relevant minimum or maximum value. If the confidence is sufficient, no further analysis is required and the output is this first result. Otherwise, additional analysis is performed and an alternate output is created.

## 8.2 Second-Order Meta-algorithmics and Targeting the “Fringes”

Why might a system architect decide to use a second-order meta-algorithmic pattern in place of a first-order pattern? One reason is the data to be analyzed represent two or more relatively distinct populations—once the input is assigned to the correct population, downstream analysis is greatly simplified. This means that there must be a good way to identify the existence of these populations. Typically, the smaller populations are obscured by the larger population(s). One of the reasons to deploy meta-algorithmics is to be able to identify these smaller populations. Another reason to be able to target each smaller population with an additional generator. Each of these tasks can be assisted by the confusion matrix.

The general form of the confusion matrix is shown here. The “origin class” is also referred to in the literature as the “actual” or “true” class. The “assigned class” is also referred to as the “predicted” class. I use the term “origin” class here since it more closely captures the plasticity of origin of the data—especially in this section where we will see origin classes combined, thereby changing the “actuality” or “truth” of the original rows. I use the term “assigned” class since it is more general than “predicted” and as origin classes are recombined the original predictions are somewhat altered in context:

| Origin class \ Assigned class | C1 | C2 | C3 | ... | CN |
|---|---|---|---|---|---|
| C1 | C11 | C12 | C13 | ... | C1N |
| C2 | C21 | C22 | C23 | ... | C2N |
| C3 | C31 | C32 | C33 | ... | C3N |
| ... | ... | ... | ... | ... | ... |
| CN | CN1 | CN2 | CN3 | ... | CNN |

For X = 1, ..., N, the sum C_X1 + C_X2 + C_X3 + ... + C_XN = 1.0, since these values represent how the origin class X is assigned to all of the classes in the input space. In order to use the confusion matrix for evaluation of potential secondary populations, it may need to be reorganized. One way is to use maximum confusion:

Maximum confusion = argmax ((i, j != i) ∈ 1 ... N(Cij + Cji)).

If it then makes sense to organize classes {ij} as a single aggregate class (which can be later targeted by a specific binary classifier that can distinguish Class i from Class j), we have reduced the order of the confusion matrix and identified a smaller population within the overall population. Thereafter, this class can be treated as an individual class and later disaggregated with a targeted binary or series of binary classifiers to recover the original classes. The process continues so long as the aggregation of the two classes (and/or aggregate classes) with maximum confusion results in a measurable and significant improvement in the overall predicted system performance.

A simple example is used to introduce these concepts. Suppose we have the following confusion matrix for a 4-class problem:

![](img/d287117231c28448f19c5a04242ad440_287_0.png)

Then, as shown in Table 8.1, the maximum confusion is between class 1 and class 2, for which it is 0.35. The overall accuracy of the table is 0.8, the percentage of classifications on the diagonal of the confusion matrix.

If we then combine the original classes 1 and 2 into an aggregated class, we obtain the following simplified confusion matrix:

![](img/d287117231c28448f19c5a04242ad440_287_1.png)

Table 8.1 Confusion (sum of paired off-diagonal elements {i,j}, with j > i, which is the error of mistaking class i with class j, or vice versa). The maximum confusion is for (i = 1, j = 2), for which the confusion is 0.35

| i | j (where j > i) | Confusion = (Cj + Ci) |
|---|---|---|
| 1 | 2 | 0.15 + 0.2 = 0.35 |
| 1 | 3 | 0.1 + 0.05 = 0.15 |
| 1 | 4 | 0 + 0 + 0 = 0 |
| 2 | 3 | 0.05 + 0.05 = 0.1 |
| 2 | 4 | 0.05 + 0.0 = 0.05 |
| 3 | 4 | 0.05 + 0.1 = 0.15 |

The larger confusion matrix is transformed into this one remembering that each row sums to 1.0. The overall accuracy of the aggregated confusion matrix is now 0.875. The overall system accuracy can then be improved by focusing on creating a high-accuracy binary classifier for original classes 1 and 2.

This approach is recursive. Next, the aggregate of original classes 1 and 2 and the original class 3 can be aggregated, based again on this combination having the maximum confusion, 0.175, of the three confusions in the simplified confusion matrix above—the other two being, 0.5 and 0.15. This aggregation is used to create a new 2 x 2 confusion matrix as follows:

| | Assigned class |
|---|---|
| Origin class | [0.95 0.05] |
| class | [0.1 0.9] |

This further simplified confusion matrix has an accuracy of 0.925 for distinguishing class 4 from the aggregation of classes 1, 2, and 3. In order to make this step worthwhile, a highly accurate classifier for distinguishing class 3 from the aggregate of classes 1 and 2 must be created.

The equation for maximum confusion, while simple, is quite powerful. The example above shows how it can be used to aggregate classes into a single cluster of classes, suitable for a binary-decision-tree-based classification approach. However, it can also be used to create multiple clusters sequentially. To illustrate this, consider the following 6-class confusion matrix:

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 0.71 | 0.07 | 0.04 | 0.01 | 0.15 | 0.02 |
| 2 | 0.01 | 0.82 | 0.01 | 0.13 | 0.01 | 0.02 |
| 3 | 0.04 | 0.03 | 0.75 | 0.05 | 0.02 | 0.11 |
| 4 | 0.02 | 0.07 | 0.03 | 0.85 | 0.01 | 0.02 |
| 5 | 0.04 | 0.01 | 0.02 | 0.02 | 0.90 | 0.01 |
| 6 | 0.03 | 0.04 | 0.24 | 0.05 | 0.03 | 0.61 |

In this confusion matrix, the mean of the diagonal elements is 0.773, which is the overall accuracy of the 6-class classification. The sum of each individual row is 1.0, corresponding to 100% of the samples of each origin class. Since this is a normalized confusion matrix, the accuracy is also equal to the recall. The sum of the columns, however, shows that some classes act as attractors and others as repellers. Attractors have sums greater than 1.0, meaning that they are more likely to be false positives, but also in general more likely to have higher recall, than repellers if their accuracies are equal. Attractors could also be interpreted in terms of classifier bias.

Repellers, meanwhile, have sums less than 1.0, meaning that they are more precise than attractors if their accuracies are equal. In practice, the accuracies are not equal, but these are the expected trends. To that end, Table 8.2 shows that, for the 6-class confusion matrix above, the two repellers have higher relative precision and much lower relative recall than the four attractors.

In Table 8.3, the confusion values for all pairs of classifiers are shown. The maximum is for i = 3, j = 6. Thus, the obvious first choice is to combine classes 3 and 6 into an aggregate
