
### Table 8.7 Mean number of classifications to evaluate before finding correct classification for different document classification engines or meta-algorithmic patterns. Note that the TF*IDF engine is actually slightly better than the Mohomine engine, and both of these are significantly better than the Bayesian engine. The top meta-algorithmic patterns are significantly better than any single engine. The Weighted Confusion Matrix pattern provides the best overall results of any meta-algorithmic pattern, and an 18.9% reduction in mean rank of correct classification compared to the best individual engine, TF*IDF.

| Approach | Mean Number of Classifications Attempted until the Correct One Is Obtained |
| --- | --- |
| 100% "perfect" classifier | 1.000 |
| Bayesian | 2.877 |
| Mohomine | 1.904 |
| TF*IDF | 1.891 |
| Weighted Confusion Matrix (0.56, 1.28, 0.96) | 1.533 |
| Weighted Confusion Matrix with Output Space Transformation (1.0, 0.208, 0.185) | 1.554 |

Amount of processing time a downstream document processing task will take: for example, the identification and extraction of indices associated with a particular form (name, address, loan amount, patient ID, etc.). If we assume that the incorrect classifications can be automatically detected during the processing, then the amount of processing is directly proportional to the mean rank of the correct classification. This value is presented in Table 8.7 for each of the three engines and for the two most effective meta-algorithmic patterns investigated.

Table 8.7 illustrates the central tendency, or mean rank of the correct classification, results. The best results for any system are those for the Weighted Confusion Matrix pattern with optimal engine weighting: 0.56 for Bayesian, 1.28 for Mohomine, and 0.96 for TF*IDF. For this pattern, the correct classifier had a mean ranking of 1.533, only 53.3% higher than a perfect classifier. The second-order meta-algorithmic pattern with the highest classification accuracy—the Weighted Confusion Matrix with Output Space Transformation where αBayesian = 1.0, αMohomine = 0.208, and αTF*IDF = 0.185—did not, however, provide a better mean rank of classification than the Weighted Confusion Matrix pattern. Its value, 1.554, was nevertheless also significantly better than that of any individual engine.

Another way of looking at the mean ranking of the correct classification of data is to determine what percentage of incorrect classifications remains after the first M classes (where M <= N, the total number of classes) ranked classes have been considered. This is shown in Tables 8.8 and 8.9 for the top two meta-algorithmic patterns. The best results, in agreement with Table 8.7, are obtained for the Weighted Confusion Matrix pattern as summarized in Table 8.8. The results describe what percentage of classification errors remain after the first M classes, when M = 1–8. The total number of classes, N, is 20. Thus, when M = 8, a full 40% of the possible classes have been evaluated. Nevertheless, almost 10% of the correct classifications are not in the set of eight highest confidence outputs of the Bayesian engine. This value is smaller for the Mohomine engine (3.8%) and still smaller for the TF*IDF engine (2.6%). However, applying the weighted confusion matrix approach reduces this error to less than 1.2%, a huge improvement even over the TF*IDF pattern.

In Table 8.9, the meta-algorithmic pattern considered is the Weighted Confusion Matrix with Output Space Transformation. For this pattern, the optimum Bayesian, Mohomine,

### Table 8.8 Remaining classification errors after the first M classes have been considered for the Weighted Confusion Matrix pattern and each of the three individual document classification engines. The last column provides the percent improvement for the meta-algorithm pattern over the best single engine (which is Mohomine for M = 1–5 and TF*IDF for M = 6–8). The meta-algorithm pattern is always significantly better than any single engine, and its relative improvement increases with M

| M | Weighted Confusion Matrix Pattern (%) | Bayesian (%) | Mohomine (%) | TF*IDF (%) | Improvement, Meta-algorithm (%) |
| --- | --- | --- | --- | --- | --- |
| 1 | 20.13 | 37.59 | 22.69 | 28.69 | 11.3 |
| 2 | 9.61 | 27.12 | 12.00 | 16.16 | 19.9 |
| 3 | 6.13 | 21.70 | 8.21 | 10.98 | 25.3 |
| 4 | 4.28 | 18.07 | 6.60 | 7.63 | 35.2 |
| 5 | 3.08 | 15.70 | 5.44 | 5.70 | 43.4 |
| 6 | 2.28 | 13.61 | 4.58 | 4.56 | 50.0 |
| 7 | 1.73 | 11.73 | 4.19 | 3.59 | 51.8 |
| 8 | 1.19 | 9.85 | 3.81 | 2.63 | 54.8 |

### Table 8.9 Remaining classification errors after the first M classes have been considered for the Weighted Confusion Matrix with Output Space Transformation pattern and each of the three individual document classification engines. The last column provides the percent improvement for the meta-algorithm pattern over the best single engine (which is Mohomine for M = 1–5 and TF*IDF for M = 6–8). This meta-algorithmic pattern is always significantly better than any single engine, but lesser so than the Weighted Confusion Matrix pattern of Table 8.8. The relative improvement of the meta-algorithmic pattern compared to the best single engine is maximum for M = 6 (46.9%), also unlike for the Weighted Confusion Matrix pattern (which continues to rise with M, reaching 54.8% by M = 8 in Table 8.8)

| M | Weighted Confusion Matrix with Output Space Transformation pattern (%) | Bayesian (%) | Mohomine (%) | TF*IDF (%) | Improvement, Meta-algorithm (%) |
| --- | --- | --- | --- | --- | --- |
| 1 | 19.74 | 37.59 | 22.69 | 28.69 | 13.0 |
| 2 | 9.36 | 27.12 | 12.00 | 16.16 | 21.9 |
| 3 | 5.78 | 21.70 | 8.21 | 10.98 | 29.6 |
| 4 | 4.10 | 18.07 | 6.60 | 7.63 | 37.9 |
| 5 | 3.13 | 15.70 | 5.44 | 5.70 | 42.5 |
| 6 | 2.42 | 13.61 | 4.58 | 4.56 | 46.9 |
| 7 | 1.97 | 11.73 | 4.19 | 3.59 | 45.1 |
| 8 | 1.56 | 9.85 | 3.81 | 2.63 | 40.7 |

and TF*IDF alpha values are 1.0, 0.208, and 0.185, respectively. For M = 1–4, this meta-algorithmic pattern outperforms any of the three individual engines, and also the Weighted Confusion Matrix. However, for M = 5–8 (as in the mean), it is outperformed by the Weighted Confusion Matrix pattern. The Weighted Confusion Matrix with Output Space Transformation pattern, in fact, provides its maximum percent improvement over the single best engine for M = 6.

Clearly, the two meta-algorithmic patterns tested that provided the best overall classification results, as shown in Tables 8.8 and 8.9, significantly increase the likelihood of providing the correct classification (thus enabling the automatic extraction of correct index values) for a given value of M. The improvement percentages provided in the last column of these tables, however, is if anything an underestimate of the system value. As Table 8.7 shows, a “perfect” classifier requires 1.0 mean attempts at classification before finding the correct classification. The Bayesian engine takes an extra 1.877 classification attempts, in the mean, before providing the correct class and thereby leading to the correct extraction of document information. The Mohomine engine, however, requires only an extra 0.904 classification attempts before providing the correct classification. This is less than half as many as the Bayesian engine. The TF*IDF engine, with a mean value of 0.891 extra classifications, is still better. However, in comparison, the Weighted Confusion Matrix pattern, requiring a mean of just 0.533 extra classification attempts, thus requires 40.2% less than the TF*IDF engine, 41.0% less than the Mohomine engine, and 71.6% less than the Bayesian engine. In many real-world systems, this metric—mean number of extra classifications expected before determining the correct class—is more important than simple accuracy (the percent of highest ranked classifications that are interesting).

Another interesting aspect of the results in this study was the fact that many emergent correct results occurred due to the application of the meta-algorithmic patterns. Since the number of classes is large (N = 20) relative to the number of classification engines (NE = 3), it is not surprising that, for many difficult-to-classify samples, none of the three engines provides the correct class as its highest confidence classification. However, there is no guarantee that the combination of these three engines will provide the correct classification under this circumstance—in other words, lead to an “emergent” correct result. Table 8.10, however, shows that, on average, approximately one-ninth of the errors removed by the meta-algorithmic

### Table 8.10 Number and percentage of errors removed by emergence for the three best meta-algorithmic patterns (20% training condition). Note that 18 of the 62 additional errors removed by output space transformation when coupled with the weighted confusion matrix approach (29%) are due to emergence

| Meta-algorithmic Pattern | Number of Errors Less than Mohomine Engine by Itself | Number of Errors Removed by "Emergence" | Percentage of Errors Removed by "Emergence" |
| --- | --- | --- | --- |
| Confusion Matrix | 288 | 39 | 13.5% |
| Weighted Confusion Matrix | 341 | 29 | 8.5% |
| Weighted Confusion Matrix with Output Space Transformation | 403 | 47 | 11.7% |
