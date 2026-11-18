FKRP, four different clustering processes were used: HAC, FCA+ HAC, FCA+ SVM, and SOM. We first examined the clustering results of FKRPkl and QKkl. The clustering results of FKRPkl and QKkl using HAC, FCA+HAC, SOM, and FCA+SVM are shown in Table 3 and denoted as FKRPklHAC, FKRPklFCA+HAC, FKRPklSOM, QKklHAC, QKklFCA+HAC, QKklSOM, QKklFCA+SVM, respectively. As shown in Table 4, the clustering results of QKkl are better than FKRPkl in all cases. For example, the average precision and recall values of QKklFCA+HAC are 0.2848 and 0.3131, while the average precision and recall values of FKRPklFCA+HAC are 0.2713 and 0.2847. Additionally, FCA+HAC outperformed the other methods – HAC, SOM, and FCA+SVM – on both FKRPkl and QKkl.

# Table 3.Clustering accuracy based on FKRPkl or QKkl

| Keywords | FKRP | | | Queried Keywords (QK) | | | |
|---|---|---|---|---|---|---|---|
| Clustering | HAC | FCA+ HAC | SOM | HAC | FCA+ HAC | SOM | FAC+ SVM |
| Avg. Precision | 0.2024 | 0.2713 | 0.2325 | 0.2313 | 0.2848 | 0.2642 | 0.2612 |
| Avg. Recall | 0.2205 | 0.2847 | 0.2663 | 0.2491 | 0.3131 | 0.2787 | 0.3840 |

In the following experiments, it is shown that, with TF/TF’ designed into the cluster processes, better clustering results can be obtained for FKRPkl and QKkl. Based on Gao and Lai’s (2010) results, only the first 20 higher weighted keywords were used, and the sets of 20 keywords were denoted as FKRPkl,tf and QKkl,tf, respectively. The clustering results of FKRPkl,tf and QKkl,tf using HAC, FCA+HAC, SOM, and FCA+SVM are shown in Table4 and denoted as FKRPkl,tfHAC, FKRPkl,tfFCA+HAC, FKRPkl,tfSOM, QKkl,tfHAC, QKkl,tfFCA+HAC, QKkl,tfSOM, and QKkl,tfFCA+SVM, respectively. As shown in Table 4, the clustering results of QKkl,tf are also better than FKRPkl,tf in all cases. For example, the average precision and recall values of QKkl,tfFCA+HAC are 0.5683 and 0.6482, respectively, while the average precision and recall values of FKRPkl,tfFCA+HAC are 0.5102 and 0.5769. Additionally, FCA+HAC outperforms the other methods – HAC, SOM, and FCA+SVM – on both FKRPkl,tf and QKkl,tf.

# Table 4.Clustering accuracy based on FKRPkl,tf or QKkl,tf

| Keywords | FKRP | | | Queried Keywords (QK) | | | |
|---|---|---|---|---|---|---|---|
| Clustering | HAC | FCA+ HAC | SOM | HAC | FCA+ HAC | SOM | FCA+ SVM |
| Avg. Precision | 0.318 | 0.5102 | 0.3847 | 0.3528 | 0.5683 | 0.4288 | 0.394 |
| Avg. Recall | 0.3524 | 0.5769 | 0.4133 | 0.373 | 0.6482 | 0.4678 | 0.2499 |

Moreover, from the clustering results of FCA+HAC, the precision value is increased from 0.2848 to 0.5683. In other words, the precision value is almost doubled