
three of the regions—barcode, 3D color tile, and guilloche—were considered together:

| | A | B | C | D |
|---|---|---|---|---|
| Origin class A | 0.93 | 0.02 | 0.03 | 0.02 |
| class B | 0.03 | 0.90 | 0.03 | 0.04 |
| C | 0.02 | 0.01 | 0.94 | 0.03 |
| D | 0.01 | 0.03 | 0.01 | 0.95 |

The accuracy is 0.930 and the precisions are {0.939, 0.938, 0.931, 0.913}.

The computation of these seven confusion matrices completes the training phase of the Weighted-Confusion-Matrix-based second-order meta-algorithmic pattern shown in Figure 8.11. Note that any of these seven confusion matrices corresponds to a single classifier. Of the seven, the 3D color tile + guilloche combination (the sixth confusion matrix) resulted in the highest overall accuracy on the training set, and so if we are only concerned with deploying the best classifier we would simply use this combination and deploy the system.

The testing accuracies are, as expected, somewhat lower than the training accuracies, since the training data was also used for model validation. However, the relative order of the classifiers is unchanged, and the accuracies are a maximum of 0.023 lower in the test set. These data are collected in Table 8.12.

In Table 8.12, overall classification accuracy of 92.3% was observed for the test set when the 3D color tile and guilloche features were used. This is 4.0% better than the best individual classifier, that based on the guilloche features alone, and a corresponding 34.2% reduction in error rate.

However, a plurality of classifiers creates the possibility to use a different classifier from the seven or different means of combining classifiers for each sample. In this case, we can use one or more of the confusion matrices in place of the single confusion matrix. This is effectively a form of boosting, or overloading, in which the same classifier can be used multiple times depending on which matrices are chosen. A simple means of incorporating all seven classifiers at once is outlined in the run-time phase portion of Figure 8.11. Here, each classifier reports its confidence in each class, collecting this in an OPM. Next, these values are multiplied by the weight of the classifier, which is determined for the final set of seven classifiers in the same manner as shown in Table 8.11. Again, using the inverse-error rate proportionality method to avoid negative weights, the weights for the seven classifiers named in Table 8.12 are 0.054, 0.133, 0.139, 0.155, 0.118, 0.208, and 0.193, respectively. Finally, these values are multiplied by the appropriate precision value for the particular class and classifier.

An example illustrates this approach. Suppose that the barcode + 3D color tile classifier reports confidences in classes {A, B, C, D} of {0.21, 0.43, 0.19, 0.17}. Then, these values are multiplied by the weight of this classifier, which is 0.155, to produce the values {0.033, 0.067, 0.029, 0.026}. Finally, these values are multiplied by the appropriate precision values of {0.912, 0.913, 0.882, 0.946} to yield the final set of classification confidences of {0.030, 0.061, 0.026, 0.025}. Similarly, the other six classifiers will produce a confidence for each of the four classes. These confidences are not normalized since they reflect the weighting of the individual classifiers. Summing over the set of classifiers produces a new meta-classifier that assigns the class based on the argmax of the final classification confidences. This is the “select highest weighted class” block in Figure 8.11.

When this meta-pattern was deployed, its accuracy on the test set was 93.3%, a modest improvement over the best Weighted Confusion Matrix pattern at 92.3%. This reduced the error rate by 13.0%. No improvement over this accuracy was observed when leaving out one or more of the classifiers and performing the same procedure, although leaving out classifiers (1) and (5), individually or together, resulted in the same 93.3% accuracy.

There are additional approaches that can be taken after the seven weighted confusion matrices are computed. These approaches can use one or more of the following variations on the pattern:

- 1. The weighting of the individual classifiers. For example, four other methods for weighting not considered here are summarized in Table 6.6.
- 2. The manner in which to treat the classification confidence values. For example, only the top one, two, or three values can be kept.
- 3. Thresholding the precision values. For example, if precision is below a threshold value, it is assigned a value of 0.0 and so does not contribute to the final weighting.
- 4. Leaving out one or more of the combinational classifiers, as described above.

For the problem set in this section, applying classifier (3) and ignoring the classification confidence values when the precision was below 90% modestly increased (one more result was correct out of 400) the test accuracy to 93.5% (and also increased the training accuracy). This was the highest overall test accuracy achieved.

In summary, this section highlights the power of the Weighted Confusion Matrix approach. It also shows that hybridization of classifiers offers new opportunities to deploy meta-algorithmic expertise garnered from more than one pattern to create a more accurate overall system. In this case, Weighted Voting and Predictive Selection pattern principles were used to improve the overall accuracy of the classification system.

## 8.4 Secondary Domains

The two remaining second-order meta-algorithmic patterns are illustrated for image segmentation and speech recognition applications. As opposed to the relatively complicated meta-algorithmic application described in Section 8.3.4, these represent relatively straightforward, unaltered use of the pattern templates defined in Section 6.3.

### 8.4.1 Image Segmentation

An image segmentation application is used to illustrate the implementation of the Predictive Selection with Secondary Engines pattern introduced in Section 6.3.4. The schematic for the application is given in Figure 8.12, which is a straightforward implementation of Figure 6.11, with no modification in the architecture of the components (note that the training phase is omitted).

![](img/d287117231c28448f19c5a04242ad440_318_0.png)

Figure 8.12 Predictive Selection with Secondary Engines second-order meta-algorithmic pattern as applied to the image segmentation task described in the text

For the Predictive Selection with Secondary Engines pattern, the image is immediately associated with a given image category. In this case, medical images comprising the superset of those shown in Figure 7.9 were used. This set included three different types of implants—Ti/TiO2, NiTi aka nitinol, and Ca3(PO4)2 that was also designated tricalcium phosphate or TCP. The latter, being a light colored ceramic, is readily distinguishable from the first two. The first two, however, both being metals largely based on titanium, are much more difficult to distinguish. A simple decision tree algorithm, involving only two binary decisions, is used for the predictive assignment of the image to the category:

- 1. Determine if a Ca3(PO4)2 or a {(Ti/TiO2),(nitinol)} implant.
- 2. If a {(Ti/TiO2),(nitinol)} implant, determine if Ti/TiO2 or (nitinol) implant.

The first decision is easily performed using a threshold operation on the histogram of the image, and had an accuracy of 100% for the images tested (approximately 150/implant type). If the implant type was determined to be Ca3(PO4)2, then segmenter A was chosen to identify Ca3(PO4)2 regions distinct from bone and non-bone (e.g., intracortical void) regions of the image. Performing image analysis with segmenter A requires roughly 80 times the processing of the predictive step of the process.

If, however, the implant was found to have a Ti/TiO2 or nitinol implant, then the images are analyzed separately to distinguish the two types of metals. Differences in intensity—nitinol was much lighter than the Ti/TiO2—and differences in porosity—the nitinol had more pores within the metallic areas—were used together, again affording 100% accuracy for the images tested. This step required roughly 20 times the processing of the predictive step of the process. This step, which identified metallic implant regions, is segmenter B. Conveniently, it provided all of the metallic regions as output, obviating the need to identify them in the downstream step, described next.

If the implant material was Ti/TiO2 or nitinol, then all that remained was to find the bone and nonbone regions, a process that required roughly 30 times the processing of the predictive step of the process (segmenter C). The overall relative processing requirements using this approach are as follows:

- 1. Ca3(PO4)2: 1× + segmenter A = 1× + 80× = 81×
- 2. Ti/TiO2: 1× + segmenter B + segmenter C = 1× + 20× + 30× = 51×
- 3. Nitinol: 1× + segmenter B + segmenter C = 1× + 20× + 30× = 51×

If the image classes each represent one-third of the input, then the mean processing time is 61× the processing of the predictive step of the process.

Originally, the image segmentation software was written without the benefit of meta-algorithmics. The original software thus had to identify and segment all five potential region types at once. This added complexity resulted in a mean processing time of approximately 135× the processing of the predictive step of the meta-algorithmic process.

Unlike many of the other examples in this chapter, this paper is focused on reducing the processing time. Accuracy is not a consideration, since 100% accuracy during segmentation was obtained both with and without applying the meta-algorithmic pattern (Figure 8.12). Robustness, also, was not an explicit consideration, although it is clear that the decision tree approach used for the predictive selection portion of the pattern does make the system more
