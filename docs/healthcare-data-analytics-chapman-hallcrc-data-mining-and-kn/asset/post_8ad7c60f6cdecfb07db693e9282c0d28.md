

| | | Actual Outcome | | |
|---|---|---|---|---|
| | | Positive | Negative | |
| Prediction Model Outcome | Positive | True Positive (TP) | False Positive (FP) | Positive Predictive Value (Precision) = TP / (TP + FP) |
| | Negative | False Negative (FN) | True Negative (TN) | Negative Predictive Value = TN / (TN + FN) |
| | | Sensitivity (Recall) = TP / (TP + FN) | Specificity = TN / (FP + TN) | Accuracy = (TP + TN) / (TP + FP + TN + FN) |

FIGURE 10.7: Various evaluation metrics derived from the confusion matrix.

**Sensitivity** Sensitivity, which is also known as the *true positive rate* (TPR) or *Recall*, measures the ratio of actual positives that are correctly identified. The formal definition of the sensitivity is
Sensitivity = \(\frac{TP}{TP + FN}\). (10.56)

**Specificity** Specificity, which is also known as the *true negative rate* (TNR), measures the ratio of actual negatives that are correctly identified [107]; this measurement can be employed in those problems where the negative individuals are more interesting, and it can be defined as:
Specificity = \(\frac{TN}{TN + FP}\). (10.57)

**False positive rate** The false positive rate (FPR) measures the ratio of actual negatives that are incorrectly identified, which is formalized as:
FPR = \(\frac{FP}{TN + FP}\). (10.58)

**Precision** Precision, which is also known as the *positive predictive value* (PPV), measures the ratio of true positives to predicted positives [108]; this measurement is suitable for those problems where the positive individuals are considered more important than the negatives, and it can be mathematically represented as:
Precision = \(\frac{TP}{TP + FP}\). (10.59)

**F-measure** F-measure [109] is the harmonic mean of recall and precision:
F-measure = \(\frac{2 \times Precision \times Recall}{Recall + Precision}\). (10.60)

Thus, a high value of F-measure indicates that both precision and recall are reasonably high [51]. F-measure varies in the range [0, 1] where the best value is reached at 1 and the worst score will be 0.

### 10.5.1.5 ROC Curve

The receiver operating characteristic (ROC) curve is a graphical technique that can be used to measure and visualize the performance of a prediction model over the entire range of possible cutoffs [110]. In the biomedical domain, the ROC curve has been employed in the evaluation of disease diagnosis [111]. In an ROC curve (see Figure 10.8), the x-axis is the false positive rate (FPR) and the y-axis is the true positive rate (TPR). The cutoff varies from the highest possible value, where all subjects are predicted as negative (TPR = 0, FPR = 0), to the lowest possible value, where all subjects are predicted as positive (TPR = 1, FPR = 1), and in each possible cutoff, the TPR and FPR are calculated based on the corresponding confusion matrix.

![](img/50a51346ec471db6f667fc996890a01c_389_0.png)

FIGURE 10.8: An example of a ROC curve.

For an ideal model, TPR = 1 and FPR = 0; that is, the area under the ROC curve (AUC) [112] will be equal to 1. In [112, 113], the meaning of AUC is thoroughly discussed in more detail, and it has been proved that AUC is equal to the probability that a binary classifier will give an arbitrary positive record a higher score than an arbitrary negative record, conditional on the assumption that the positive individual should receive a higher score than the negative one. A random classifier's AUC is 0.5, and when AUC is higher than 0.5, the higher the AUC value, the better the prediction model. When AUC is less than 0.5, it does not mean the prediction model is bad; however, it means the assumption made by the model is incorrect and hence, to solve this problem, we just need to exchange the definition of the positive individual and negative individual.

### 10.5.1.6 C-index

C-index, or the concordance probability, is used to measure the performance of a regression model [114]. Originally, it was designed to evaluate the performance of the survival estimation [115, 116]. Consider a pair of bivariate observations (y1, ŷ1) and (y2, ŷ2), where yi is the actual observation, and ŷi is the predicted value. The concordance probability is defined as:

```
c = Pr(ŷ1 > ŷ2 | y1 ≤ y2). (10.61)
```

Thus, we can see that if \(\hat{y}_i\) is binary, then the C-index is the AUC. As this definition is not straightforward, in practice, there are multiple ways to calculate the C-index. In 1982, Harrell et al. proposed the first definition of the C-index [115]. Later, Heagerty and Zheng defined the \(c_\tau\) in [117] which is calculated based on AUC values at all possible observation times. In [118], a c-index that is specific for the Cox model was designed. Among these three methods, Harrell et al.’s C-index [115] is suitable for all cases; in contrast, in [117] and [118] the C-index is designed specifically for the proportional hazards model, where \(X\hat{\beta}\) (see Section 10.4.3) is used instead of the estimated outcome \(\hat{y}_i\).

## 10.5.2 Validation

In Section 14.6, we reviewed several quantitative metrics used for estimating the performance of clinical prediction models, and the model can be evaluated based on its performance on an unseen testing data. This section reviews some of the commonly used validation techniques that can provide an unbiased estimate for the evaluation of a predictive model. In general, these techniques fall into two categories: internal validation and external validation.

### 10.5.2.1 Internal Validation Methods

The internal validation works by randomly separating the training data and the testing data from the dataset where the labels of the individuals are already known. Here we briefly introduce two of the most commonly used internal validation methods: cross-validation and bootstrap validation.

**Cross-Validation** In k-fold cross-validation, first, the labeled dataset will be randomly partitioned into k equal-sized subsets based on uniform distribution. Then one subset is chosen as the testing dataset, while the remaining k-1 subsets are used to train the model [119]. This process is repeated k times and each time a different subset is used as the testing dataset; therefore, each individual is used for training exactly once, and each time the training dataset is different from the testing dataset. Finally, the model will be evaluated based on either the averaged performance of k subsets or the combined prediction of all samples. Using the cross-validation scheme, a model can achieve a relatively high performance by fully using all the datasets, and the variance of the estimated performance metric tends to be very low because of the multiple rounds. Through empirical analyses, Kohavi et al. indicated that the tenfold cross validation is the best choice in many practical situations [120].

**Bootstrap Validation** In cross-validation there are no duplicate samples in the training dataset, while in bootstrap the training records are sampled with replacement, and the number of bootstrap samples is the same as the original samples [121]. In cross-validation, sampling is based on the uniform distribution; thus, it assumes that the data distribution of training data and testing data are the same, and the variance of the estimated performance metric is introduced by insufficient sampling. However, in bootstrap validation the data distribution of training data and testing data are not the same but are approximately similar; the training samples follow the empirical distribution of the original data. It has been proved that if the number of the original samples is sufficiently large, the training dataset will contain around 63.2% of the original samples, and the remaining 36.8% is called OOB (out of bag) data. In bootstrap validation, B bootstrap samples are repeatedly generated based on the above strategy; a prediction model is learned for each bootstrap sample, and the model is evaluated using both the original data and the corresponding OOB data. The final prediction error will be a combination of the training error and the testing error. This approach guarantees the stability of the performance estimate of the bootstrap validation.

