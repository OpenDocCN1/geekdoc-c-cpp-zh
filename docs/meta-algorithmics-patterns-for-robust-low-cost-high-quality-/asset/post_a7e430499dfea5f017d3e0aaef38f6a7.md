
## Expert Feedback: training phase

### Training voice content

### Generate training data confusion matrix

| | C1 | C2 | ... | Cn |
|---|---|---|---|---|
| C1 | C11 | C12 | ... | C1n |
| C2 | C21 | C22 | ... | C2n |
| ... | ... | ... | ... | ... |
| Cn | Cn1 | Cn2 | ... | Cnn |

### Positive and negative content rules

### Determining positive and negative content rules:

- Ranges of input-bands 1-8 of the FT: the voice signal (8 possible rules)
- Co-occurrences of input-anomalies in two bands simultaneously (28 possible rules)
- Ratios of two bands (28 possible rules)

## Expert Feedback: run-time phase

### New voice content

Obtain voice classification using the binary classifier [Simske, Li, and Aronoff, 2005]

Retrieve expert feedback salient to this column in the confusion matrix

| | C1 | C2 | ... | Cn |
|---|---|---|---|---|
| C1 | C11 | C12 | ... | C1n |
| C2 | C21 | C22 | ... | C2n |
| ... | ... | ... | ... | ... |
| Cn | Cn1 | Cn2 | ... | Cnn |

### Positive and negative content rules

Does any expert feedback rule apply?

Accept expert output

Accept original output

Figure 9.3 Schematic for the Expert Feedback pattern as applied to the voice identification problem described in the text

Found it efficient to target columns in the confusion matrix starting with the lowest precision. That column is shown here:

| | A |
|---|---|
| A | 0.80 |
| B | 0.11 |
| C | 0.20 |
| D | 0.06 |

Of the three off-diagonal elements in this column, the [A,C] element—corresponding to the misassignment of an element from class C to class A—was considered first since it had the greatest probability of any of the misclassifications. An expert feedback rule about one of the 64 features (the ratio of bands 2 and 7, in this case) was found to correctly reclassify 0.05 of the [A,C] elements to the correct [C,C] element, with lesser collateral reclassification. Collateral reclassification is the process by which other elements in the column are also, in this case incorrectly, reassigned to the column associated with the correct reclassification. In this case, 0.01 of each of the elements [A,A], [A,B], and [A,D] is reassigned based on the rules. The “A” and “C” columns are thus altered to the following after this rule is applied:

| | A | | | C |
|---|---|---|---|---|
| A | 0.79 | and | A | 0.09 |
| B | 0.10 | | B | 0.08 |
| C | 0.15 | | C | 0.64 |
| D | 0.05 | | D | 0.09 |

As can be seen from these columns, some reclassifications—in this case of [A,B] to [C,B] and [A,D] to [C,D]—do not affect the overall system accuracy. They do, however, assign a new set of inputs to column “C” and thus will change the nature of that column. This is important to note since a different set of expert rules may now prove relevant to that column. Regardless, incorporating these new columns, the overall confusion matrix now becomes

| Origin class \ Assigned class | A | B | C | D |
|---|---|---|---|---|
| A | 0.79 | 0.06 | 0.09 | 0.06 |
| B | 0.10 | 0.66 | 0.08 | 0.16 |
| C | 0.15 | 0.13 | 0.64 | 0.08 |
| D | 0.05 | 0.11 | 0.09 | 0.75 |

The precisions of the columns are now 0.725, 0.688, 0.711, and 0.714, respectively. The overall accuracy has improved to 0.710. Column “B,” with the lowest current precision, is next probed for expert rules using the 64 metrics collected. We continue along these lines until no further improvement in the overall accuracy of the confusion matrix is obtained after searching all four columns in order of increasing precision. Experience has shown that improvements in overall accuracy must be greater than a certain threshold, to prevent overtraining. For this simple voice classification system, we chose a threshold of 0.004: if applying the rule does not result in an overall accuracy improvement of 0.004 or more, then it is not applied. This heuristic is based on validation experiments that showed values below 0.004 were unlikely to represent an actual improvement as opposed to focusing on a local minimum.

With this process and threshold, a total of seven rules—two each for columns “A,” “B” and “C” and one for column “D”—were applied and the final confusion matrix obtained was

| | Assigned class |
|---|---|
| | A | B | C | D |
| Origin class A | 0.82 | 0.06 | 0.07 | 0.05 |
| B | 0.09 | 0.68 | 0.09 | 0.14 |
| C | 0.15 | 0.10 | 0.66 | 0.09 |
| D | 0.05 | 0.10 | 0.07 | 0.78 |

For this final confusion matrix, the column precisions are 0.739, 0.723, 0.742, and 0.736, respectively. The overall accuracy is now 0.735, an improvement of 3.5% and a reduction in the error rate of 11.7%. This result is promising, and indeed held up for the test data, in which the original classification accuracy was 68.8% and the post-Expert Feedback classification rate was 73.0%.

This 13.5% reduction in error rate for test data was only 6.7% if the thresholding requirement (accuracy must increase by 0.004 or more, or do not apply the rule) was not employed. That is, with the threshold set at 0.000 for rules based on training data, several more rules were employed, which in combination reduced the improvement in error rate on test data.

Some other results of the Expert Feedback approach employed are also worth noting. First off, after applying the expert rules, the variability of the column precisions drops significantly: Before applying the expert rules, column precisions (mean ± standard deviation) are 0.702 ± 0.018. After applying the expert rules, column precisions are 0.735 ± 0.008. There is clearly an effect of applying the rules to homogenize the column precisions. This can be viewed in some ways, as the rules “exploring” the interclass space and thus making decisions more balanced across the classes. This interpretation is also supported by the decrease in variance of the off-diagonal elements (from 0.044 to 0.039) and the decrease in variance of the diagonal elements (from 0.093 to 0.077).

Finally, it should be noted that, while this pattern certainly improved the biometric voice recognition accuracy, it is almost certain to have created a less flexible system. In addition to adding a set of seven rules that must be evaluated, these rules must be evaluated in order. Thus, not only are the variances between training and test data added for all the rules but also for the relative importance, or order, of all of the rules. This means that differences between training and test sets, and changes in input over time, are almost certain to result in obviating the values of the expert rules. As a consequence, this system is nonrobust to change. It is not recommended, therefore, to deploy this pattern to systems in which there is a paucity of training data or in which the system input consistently changes. The good results shown in this section are the exception that proves the rule: the training and test sets were very highly correlated by design.

## 9.3.4 Security Printing

The Generalized Hybridization pattern, introduced in Section 6.4.7, will be illustrated for the field of security printing. As opposed to the Regional Optimization pattern illustrated Section 9.3.2—which compares a plurality of meta-algorithmic patterns for different partitions of input—the Generalized Hybridization pattern is used to optimize the combination and sequence of first- and second-order meta-algorithmic patterns used for _all partitions_ of a given—generally large—problem space.

Few domains are as broad as security printing in terms of machine intelligence applications. Virtually any digitally printed item can be engineered to carry an expert set of data. In addition, printed regions contain implicit information related to the printing process—from halftoning to ink/substrate interaction—which can be used for inspection, authentication, and/or forensic purposes. For this section, we address generalized hybridization as it applies to a wide plethora of security printing analysis, and show how it can be generalized to incorporate both explicit and implicit data embedded marks.

The generalized approach is shown in Figure 9.4. Before the training phase, the set of meta-algorithmic pipelines to be considered must be determined. Typically, these are second-order meta-algorithms: if they are all first-order meta-algorithms, for example, the system will often become, after training, one of the second-order meta-algorithmic systems (Majority Voting or Weighted Confusion Matrix, Majority Voting or Best Engine, etc.). Regardless, Generalized Hybridization obviously is intended to provide a broad pattern that can be used to catch any and all combinations and/or sequences of lower-order meta-algorithmic patterns as possible deployment candidates.

For each meta-algorithmic pipeline to be considered, the correct data and data structures to support them during the run-time must be collected. This includes generator confidence values, error rates, classes and alternative settings, among others, appropriate for each of the meta-algorithmic pipelines.

In order to illustrate the generalized hybridization, both explicit and implicit data carrying regions are considered. However, as opposed to classification accuracy, we are targeting overall system robustness. This means that the configuration of the overall system includes both a default pipeline and one or more pipelines customized to specific data input. As described in Section 8.3.4, hybridized security printing approaches may use more than one type of security printing feature, or deterrent, to provide authentication. If multiple features are used, then each feature can be processed as shown in Figure 9.4 with, potentially, entirely distinct sets of meta-algorithmic pipelines.

In Figure 9.4, the training phase involves collecting image data for the security printing feature. This data will later be used during the run-time phase to correlate with the correct meta-algorithmic pipeline. Ten features are calculated for this simple experiment: (1) mean image hue, (2) mean image intensity, (3) mean image saturation, (4) median red region size, (5) median blue region size, (6) median green region size, (7) percent black pixels after thresholding using (Otsu, 1979), (8) median red pixel run length, (9) median blue pixel run length, and (10) median green pixel run length. The values for each of these features are normalized for the whole training set by subtracting the mean and then dividing by the standard deviation (so each feature was $\mu \pm \sigma = 0.0 \pm 1.0$). For each image, a distance measurement was computed with respect to the set of feature means for each class. The distance of an image sample, S, from the mean feature values of the cluster C is the sum of the
