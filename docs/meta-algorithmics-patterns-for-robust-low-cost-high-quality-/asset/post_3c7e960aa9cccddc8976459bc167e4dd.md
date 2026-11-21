
![](img/d287117231c28448f19c5a04242ad440_329_0.png)

Figure 9.1 Schematic for deploying the Confusion Matrix for Feedback third-order meta-algorithmic pattern for document classification as described in the text

thresholding they employed for object segmentation) were used to extract objects associated with movement during a short (1.0s burst) video of 5 frames/s. The first and last frames were then used to assess moving objects. The traffic objects, all moving, belonged to five classes that were roughly equally represented in the videos: pets, people, bicycles, cars, and trucks. Half of the 100 burst video samples were assigned to training and half were assigned to testing. The average burst video featured approximately two moving objects.

The Regional Optimization pattern was originally described in Figure 6.22, and its deployment in this example is illustrated in Figure 9.2. As in Chapter 6, the training and run-time phases are straightforward. Training content is collected for every “region” of input space to be optimized during the training phase, and assigned to the appropriate region from among a plurality of regions. The appropriate meta-algorithmic patterns are then configured for each region, or subclass or input. Rather than selecting a single classifier for each subclass when deployed for the test data, however, this pattern selects the best individual meta-algorithmic pattern from the possible set.

The “regions” for which the output-determining meta-algorithmic pattern was selected were specific subranges in the range of movement artifact. Motion artifact was determined by aligning the first and the last frame of the burst video, subtracting one from the other, and then thresholding the resulting “difference” image. For this “throw-away” example, a set of threshold differences of more than 24 in intensity, which varied from 0 to 255, was used for all of the images. Roughly 20% of all the frames reported percent suprathreshold pixels in each of the following five ranges: 0–1%, 1–5%, 5–10%, 10–25%, and 25% or more. For each range, six different meta-algorithmic approaches were then deployed to determine which of these provided the highest accuracy object identification on the training set. The algorithms chosen were the Voting (Section 6.2.3), Weighted Voting (Section 6.2.3), Weighted Tessellation and Recombination (Section 6.2.5), Confusion Matrix (Section 6.3.1), Weighted Confusion Matrix (Section 6.3.1) and Single Engine with Required Precision (Section 6.3.5) patterns.

The results for each of the six meta-algorithmic patterns on each of the five regions of the input space are given in Table 9.1. For the 0–1% region, the Single Engine with Required Precision pattern provided the highest accuracy (54%); for the 1–5% region, the Weighted Voting pattern provided the highest accuracy (60%); for the 5–10% region, the Tessellation and Recombination pattern provided the highest accuracy (62%); and for both the 10–25% and 25% or more ranges, the Weighted Confusion Matrix pattern provided the highest accuracies, at 78% and 68%, respectively. Using this optimum meta-algorithmic patterns for each of the five regions results in 64.4% overall object identification accuracy.

![](img/d287117231c28448f19c5a04242ad440_330_0.png)

Figure 9.2 Schematic for deploying the Regional Optimization third-order meta-algorithmic pattern for traffic image segmentation and object identification as described in the text.

Table 9.1 Accuracy results of the six different meta-algorithmic patterns for each of the five regions of input space. The highest accuracy meta-algorithmic pattern is generally different for each of the regions. Selecting the optimum meta-algorithmic pattern for each region results in an overall accuracy of 64.4%, higher than the best single meta-algorithmic pattern. Weighted Confusion Matrix, which provides 61.2% accuracy. This is an 8.2% reduction in the relative error rate

| Meta-algorithmic Pattern Deployed | 0–1% | 1–5% | 5–10% | 10–25% | 25% or more |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Voting | 0.34 | 0.42 | 0.46 | 0.48 | 0.46 |
| Weighted Voting | 0.46 | 0.60 | 0.58 | 0.66 | 0.64 |
| Tessellation and Recombination | 0.44 | 0.46 | 0.62 | 0.68 | 0.62 |
| Confusion Matrix | 0.50 | 0.54 | 0.56 | 0.74 | 0.66 |
| Weighted Confusion Matrix | 0.48 | 0.54 | 0.58 | 0.78 | 0.68 |
| Single Engine with Required Precision | 0.54 | 0.54 | 0.56 | 0.58 | 0.62 |

Had we simply used a single meta-algorithmic pattern for object identification for each of the five regions of the input space, the accuracies would have been lower—often substantially lower. The single-pattern accuracies are 43.2% for Voting, 58.8% for Weighted Voting, 56.4% for Tessellation and Recombination, 60.0% for the Confusion Matrix approach, 61.2% for the Weighted Confusion Matrix approach, and 56.8% for the Single Engine with Required Precision approach. The improvement of 3.2% in accuracy over the best individual meta-algorithmic equates to an 8.2% reduction in relative error rate.

Interestingly, in this example, an even greater (though not statistically significant) improvement was observed for the test data: 63.8% for the combined approach, 42.2% for Voting, 54.6% for Weighted Voting, 55.8% for Tessellation and Recombination, 59.2% for the Confusion Matrix approach, 60.4% for the Weighted Confusion Matrix approach, and 55.6% for the Single Engine with Required Precision approach. Here, the accuracy improved by 3.4% over that of the best individual meta-algorithmic pattern, and the error rate was reduced by 8.6%.

These results, given for a small set of burst video clips all taken within a city block of one another, are unlikely to be indicative of the best meta-algorithmic pattern to generally employ for such an object recognition task. However, the approach is illustrative of how the Regional Optimization pattern is deployed, and the relative improvement in error, while modest, may still be useful in a number of tracking, surveillance, and object recognition tasks:

### 9.3.3 Biometrics

The biometrics example illustrating the implementation of the Expert Feedback third-order meta-algorithmic pattern, as introduced in Section 6.4.4, is voice recognition. In this example, the metrics I am using are quite simple to compute—and are certainly not the best set of metrics to use to identify a speaker. I am using them to expedite the set-up of another “throw-away” example meant primarily to illustrate how the Expert Feedback pattern can be used. Each speaker is asked to read aloud a particular sentence 200 times. The noise level is varied by having the person move one step further away from a fan after each 10 readings of the sentences, and then to reverse the pattern by repeating the sentence 10 times at the farthest distance and then take one step closer for each of the remaining sets of 10 readings. Bandgap filtering of the fan noise is performed, resulting in differences in the amount of speaker signal lost. One vocalization at each of the 10 distances from the fan is added to the training and, separately, the test set. Seven individuals were tested and four of them were assigned to the “other people” class, with data for this composite individual created from the adding together of all four voice Fourier transforms (FTs). Thus, the system was designed to recognize three people, presumably who are authorized to access a system or other privileges, and not confuse them with each other or with a composite of some other potential users of the system. It is hoped that unanticipated users of the system will be more like the composite voice information though this was not explicitly tested for or guaranteed. Thus, at worst, this can be considered a 4-class voice recognition classification problem.

The signal is then processed quite simply as follows. An FT of the voice data is performed, and the spectral content is assigned to 10 bands, each containing 10% of the energy spectral density of the FT. The first 10% and last 10% band are ignored, since they are usually the noisiest and the most valuable bands. The middle eight bands are then represented as their sequential percentages of the log-frequency range from the 10% to the 90% point of the FT. These are the first eight features recorded. For example, if a signal is evenly distributed across the log-frequency range, these eight values are {0.125, 0.125, ..., 0.125}. These are types of input range measurements that are one of the types of data rules we deploy for the Expert Feedback pattern. Co-occurrences of two bands having a high percentage of the log-frequency range are then tested for. For example, if an individual’s eight values for input range are {0.2, 0.1, 0.1, 0.2, 0.1, 0.1, 0.1, 0.1}, then this person has abnormally high first and fourth band values, or a {1,4}-band co-occurrence. For L bands, there are L(L − 1)/2 such co-occurrence comparisons. For eight bands, this results in a total of 28 features.

The third type of expert feedback rule used in this meta-algorithmic pattern is ratios. Band ratios also require the pairing of two bands, providing another 28 features. This brings the total to 64 features. In the example of the previous paragraph, the ratios are {2.0, 2.0, 1.0, 2.0, 2.0, 2.0} for the first band when divided by the values for the other bands. The schematic for the application of this pattern to this task is shown in Figure 9.3.

A trained classifier (Simske, Li, and Aroff, 2005) is used to generate a confusion matrix, as shown here. The three individuals are classes A, B, and C, whilst the composite individual is class D. The precisions of each class, computed by the columns, are 0.684, 0.688, 0.720, and 0.714, respectively, for A, B, C, and D.

| | A | B | C | D |
|---|---|---|---|---|
| A | 0.80 | 0.06 | 0.08 | 0.06 |
| B | 0.11 | 0.66 | 0.07 | 0.16 |
| C | 0.20 | 0.13 | 0.59 | 0.08 |
| D | 0.06 | 0.11 | 0.08 | 0.75 |

The overall accuracy of the classification system is 0.70. We then target the off-diagonal content in the columns in order of the overall precision. Based on previous experience, I have
