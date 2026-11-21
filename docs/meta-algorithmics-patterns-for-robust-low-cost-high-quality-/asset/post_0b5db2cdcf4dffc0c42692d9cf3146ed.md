
Table 5.14 Effect of overlapped parallelism on a biometric surveillance process. The images are analyzed without subsegmentation (Case 1); subsegmented into 4, 9, or 16 equally sized subimages (Cases 2–4) without overlap; subsegmented into 4, 9, or 16 equally sized subimages with 20% neighboring overlap (Cases 5–7); or subsegmented into 4, 9, or 16 equally sized subimages with 50% neighboring overlap (Cases 8–10). The percent image area and area overlap are given by "%Span" and "%Overlap" columns, respectively. The throughput improvement for each subsegment, overall accuracy (A) and overall throughput improvement (OTI) are given in the remaining columns. See text for details

| Case | Subsegments | %Span | %Overlap | Throughput Improvement by Subsegment | A | OTI |
|---|---|---|---|---|---|---|
| 1 | 1 | 100.0 | 100 | 1.0× | 0.931 | 1.000 |
| 2 | 4 | 50.0 | 100 | 7.2× | 0.857 | 1.800 |
| 3 | 9 | 33.3 | 100 | 27.4× | 0.829 | 3.044 |
| 4 | 16 | 25.0 | 100 | 54.6× | 0.798 | 3.413 |
| 5 | 4 | 60.0 | 144 | 4.2× | 0.907 | 1.050 |
| 6 | 9 | 40.0 | 144 | 15.6× | 0.889 | 1.733 |
| 7 | 16 | 30.0 | 144 | 35.4× | 0.877 | 2.213 |
| 8 | 4 | 75.0 | 225 | 2.1× | 0.926 | 0.525 |
| 9 | 9 | 50.0 | 225 | 7.2× | 0.914 | 0.800 |
| 10 | 16 | 37.5 | 225 | 19.6× | 0.903 | 1.225 |

Table 5.15 Optimizing the parallelism by component approach of Table 5.14 through the use of three different figures of merit (FoMs). The first, A x OTI, is concerned with the product of accuracy and throughput. The second, (A/OTI) + E, is an estimate of the time to successfully analyze all of the faces in the image. The third, OTI x (E/Emin), penalizes the system in direct proportion to throughput and to relative error rate. See text for details

| Case | A (Overall Accuracy) | E (Error Rate) | OTI (Overall Throughput Improvement) | FoM, A x OTI | FoM, (A/OTI) + E | FoM, OTI x (E/Emin) |
|---|---|---|---|---|---|---|
| 1 | 0.931 | 0.069 | 1.000 | 0.931 | 1.000 | 1.000 |
| 2 | 0.857 | 0.143 | 1.800 | 1.543 | 0.619 | 0.869 |
| 3 | 0.829 | 0.171 | 3.044 | 2.524 | 0.443 | 1.228 |
| 4 | 0.798 | 0.202 | 3.413 | 2.724 | 0.436 | 1.166 |
| 5 | 0.907 | 0.093 | 1.050 | 0.952 | 0.957 | 0.779 |
| 6 | 0.889 | 0.111 | 1.733 | 1.541 | 0.624 | 1.077 |
| 7 | 0.877 | 0.123 | 2.213 | 1.941 | 0.519 | 1.241 |
| 8 | 0.926 | 0.074 | 0.525 | 0.486 | 1.838 | 0.490 |
| 9 | 0.914 | 0.086 | 0.800 | 0.728 | 1.229 | 0.642 |
| 10 | 0.903 | 0.097 | 1.225 | 1.106 | 0.834 | 0.871 |

and the overall throughput improvement (OTI) is defined as

OTI = TI(SS)/Nss,

where TI(SS) is the throughput improvement by subsegment and Nss is the number of subsegments.

As expected, there is a disproportionate improvement in throughput with decreasing subimage size (Table 5.14, fifth column from the left). For example, when the image is divided into four equally sized subimages, each subimage is processed 7.2 times as quickly. Dividing into 9 and 16 equally sized subimages results in 27.4 and 54.6 times the throughput. Accuracy, as expected, drops going in from 1–4 to 9–16 subimages (93.1% to 85.7% to 82.9% to 79.8%), largely due to the splitting up of faces by the tessellation-imposed subimage boundaries. Accuracy is improved with increasing subimage overlap: from 85.7% to 90.7% to 92.6% for the four subimage cases; from 82.9% to 88.9% to 91.4% for the nine subimage cases; and from 79.8% to 87.7% to 90.3% for the 16 subimage cases.

The OTI improves the most when there is no overlap. For the 9 and 16 subimage cases without overlap, OTI is greater than 3.0. This is an important input to Table 5.15, which provides analysis of the accuracy (and its complementary error) and the OTI in three important figures of merit (FoMs) (effectively, these are cost functions).

Table 5.15 provides the error rate, E, which is defined as 1.0 - A. The minimum error rate, designated Emin, is the error rate on the original (unsegmented) images, or Case 1. Emin is therefore 0.069. Three FoMs are then used to compare the nine parallel approaches to Case 1. The first FoM, the simplest, is the product of accuracy and OTI (a higher FoM is better here). The FoM makes no assumptions about the system’s ability to recognize errors when they occur, and thus assumes the output of the system will be used “as is.” For this FoM, most of the parallelism by component approaches outperform the nonparallel Case 1. The best FoM is obtained for Case 4, followed closely by Cases 3 and 7. In general, the improved throughput of ever-smaller subimage tessellations outweighs the loss of accuracy for this FoM.

The second FoM, defined by (A/OTI) + E, is an estimate of how much time will be required to obtain the highest accuracy output (a lower FoM result is better here). It is assumed that if the correct faces are not found, the same subimages would be analyzed as complete images (Case 1). The results closely mirror those of the first FoM, with Cases 4, 3, and 7 providing the best results.

The third FoM assumes that the particular system configuration is penalized by its relative error rate and rewarded, as usual, by its OTI. The ratio of the error rate, E, to the minimum error rate, Emin, is multiplied by OTI. For this FoM, Case 7 provided the highest value, followed by Cases 3 and 4. For this FoM, the relatively low E for the 16-fold tessellation with 20% overlap outweighs the much higher OTIs of the nonoverlapping tessellation cases.

Which of these three FoMs is the most appropriate for the system depends on how well the system is able to detect and respond to errors. If a surfeit of images from which to identify the one or more individuals of interest are available, for example, with video streams, then the first FoM, rewarding the approach for both accuracy and relative throughput, is very appropriate. If, on the other, each image is of high value in and of itself—for example, when only a few frames show the subject(s) of interest—then each image for which a high level of identification confidence is not obtained may be reanalyzed as a nonsegmented image. For this situation, the FoM defined as (A/OTI) + E is very appropriate, since it predicts the amount of time necessary to perform full image analysis in those cases when the original parallelism by component approach (e.g., one of Cases 2–10) fails. Finally, in cases where the primary cost of the system is in responding to errors—for example, when false positives lead to false arrests—the third FoM, OTI × (Emin/E), is a very appropriate FoM to use comparatively.

## 5.2.3.4 Scaled-Correlation Parallelism and Biometrics

Scaled-correlation parallelism is somewhat related to model down-sampling. In model down-sampling, there is simultaneous scaling of specific data analysis features and of the data itself. Thus, the “model” for analyzing biometrics data—for example, a signal or image—is made to be largely independent of the signal or image characteristics. Scaled-correlation parallelism, on the other hand, can use the down-sampled model to perform analysis at different scales—for example, at different sampling frequencies or image resolution—to perform higher-confidence identification than can be obtained at only a single scale. It is important to note, however, that scaled-correlation parallelism does not require model down-sampling. The same (or different default, if preferred) set of features can be analyzed at each scale and the results processed as seen in the following example.

Having discussed fingerprint identification in the context of componentization through decomposition, we now look at how fingerprint detection can benefit from scaled-correlation. In order to address this, however, it must be made clear which form of “correlation” is part of the “scaled-correlation” approach to parallelism. In this context, correlation of feature behavior and scale is generally a disadvantage, since it implies that no new interpretation is available at any scale. What is more important here is the correlation of the relative accuracy (or other FoM) for each approach for each of the different scales. This is illustrated by the example in Table 5.16.

### Table 5.16 Table distinguishing the feature correlation (“correlation across scale”), which may be helpful at indicating the best resolution to perform the analysis, from relative accuracy correlation, indicated by the delta, Δ = Accuracy(Approach A) – Accuracy(Approach B). The latter is used to determine the applicability of scaled-correlation parallelism to the task. The individual accuracies of both approaches at each resolution are indicated, and the cumulative accuracy of all scales at or above the current resolution is given in parenthesis—for example, “0.867” is the accuracy when the 600 ppi, 400 ppi, and 300 ppi results for Approach A are combined

| Resolution (ppi) | Mean Feature Correlation with the Results at Highest Resolution (“Correlation across Scale”)<br>Approach A | Mean Feature Correlation with the Results at Highest Resolution (“Correlation across Scale”)<br>Approach B | Accuracy of the Approach at Each Scale (Leads to Scaled-Correlation Parallelism)<br>Approach A | Accuracy of the Approach at Each Scale (Leads to Scaled-Correlation Parallelism)<br>Approach B | Δ = Approach A – Approach B |
|---|---|---|---|---|---|
| 600 | 1.000 | 1.000 | 0.832 | 0.735 | 0.097 |
| 400 | 0.584 | 0.643 | 0.761 (0.845) | 0.744 (0.789) | 0.017 (0.056) |
| 300 | 0.725 | 0.711 | 0.736 (0.867) | 0.687 (0.813) | 0.049 (0.054) |
| 200 | 0.583 | 0.634 | 0.803 (0.912) | 0.756 (0.837) | 0.047 (0.075) |
