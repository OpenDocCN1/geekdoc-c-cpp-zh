# Table 8.7 Mean number of classifications to evaluate before finding correct classification for different document classification engines or meta-algorithmic patterns. Note that the TF*IDF engine is actually slightly better than the Mohomine engine, and both of these are significantly better than the Bayesian engine. The top meta-algorithmic patterns are significantly better than any single engine. The Weighted Confusion Matrix pattern provides the best overall results of any meta-algorithmic pattern, and an 18.9% reduction in mean rank of correct classification compared to the best individual engine, TF*IDF.

| Approach | Mean Number of Classifications Attempted until the Correct One Is Obtained |
| :--- | :--- |
| 100% "perfect" classifier | 1.000 |
| Bayesian | 2.877 |
| Mohomine | 1.904 |
| TF*IDF | 1.891 |
| Weighted Confusion Matrix (0.56, 1.28, 0.96) | 1.533 |
| Weighted Confusion Matrix with Output Space | 1.554 |
| Transformation (1.0, 0.208, 0.185) | |

amount of processing time a downstream document processing task will take: for example, the identification and extraction of indices associated with a particular form (name, address, loan amount, patient ID, etc.). If we assume that the incorrect classifications can be automatically detected during the processing, then the amount of processing is directly proportional to the mean rank of the correct classification. This value is presented in Table 8.7 for each of the three engines and for the two most effective meta-algorithmic patterns investigated.

Table 8.7 illustrates the central tendency, or mean rank of the correct classification, results. The best results for any system are those for the Weighted Confusion Matrix pattern with optimal engine weighting: 0.56 for Bayesian, 1.28 for Mohomine, and 0.96 for TF*IDF. For this pattern, the correct classifier had a mean ranking of 1.533, only 53.3% higher than a perfect classifier. The second-order meta-algorithmic pattern with the highest classification accuracy—the Weighted Confusion Matrix with Output Space Transformation where αBayesian = 1.0, αMohomine = 0.208, and αTF*IDF = 0.185—did not, however, provide a better mean rank of classification than the Weighted Confusion Matrix pattern. Its value, 1.554, was nevertheless also significantly better than that of any individual engine.

Another way of looking at the mean ranking of the correct classification of data is to determine what percentage of incorrect classifications remains after the first M classes (where M <= N, the total number of classes) ranked classes have been considered. This is shown in Tables 8.8 and 8.9 for the top two meta-algorithmic patterns. The best results, in agreement with Table 8.7, are obtained for the Weighted Confusion Matrix pattern as summarized in Table 8.8. The results describe what percentage of classification errors remain after the first M classes, when M = 1–8. The total number of classes, N, is 20. Thus, when M = 8, a full 40% of the possible classes have been evaluated. Nevertheless, almost 10% of the correct classifications are not in the set of eight highest confidence outputs of the Bayesian engine. This value is smaller for the Mohomine engine (3.8%) and still smaller for the TF*IDF engine (2.6%). However, applying the weighted confusion matrix approach reduces this error to less than 1.2%, a huge improvement even over the TF*IDF pattern.

In Table 8.9, the meta-algorithmic pattern considered is the Weighted Confusion Matrix with Output Space Transformation. For this pattern, the optimum Bayesian, Mohomine,