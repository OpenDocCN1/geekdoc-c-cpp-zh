
FKRP, four different clustering processes were used: HAC, FCA+HAC, FCA+SVM, and SOM. We first examined the clustering results of FKRPkl and QKkl. The clustering results of FKRPkl and QKkl using HAC, FCA+HAC, SOM, and FCA+SVM are shown in Table 3 and denoted as FKRPklHAC, FKRPklFCA+HAC, FKRPklSOM, QKklHAC, QKklFCA+HAC, QKklSOM, QKklFCA+SVM, respectively. As shown in Table 4, the clustering results of QKkl are better than FKRPkl in all cases. For example, the average precision and recall values of QKklFCA+HAC are 0.2848 and 0.3131, while the average precision and recall values of FKRPklFCA+HAC are 0.2713 and 0.2847. Additionally, FCA+HAC outperformed the other methods – HAC, SOM, and FCA+SVM – on both FKRPkl and QKkl.

Table 3. Clustering accuracy based on FKRPkl or QKkl

| Keywords | FKRP | | | Queried Keywords (QK) | | | |
|---|---|---|---|---|---|---|---|
| Clustering | HAC | FCA+HAC | SOM | HAC | FCA+HAC | SOM | FCA+SVM |
| Avg. Precision | 0.2024 | 0.2713 | 0.2325 | 0.2313 | 0.2848 | 0.2642 | 0.2612 |
| Avg. Recall | 0.2205 | 0.2847 | 0.2663 | 0.2491 | 0.3131 | 0.2787 | 0.3840 |

In the following experiments, it is shown that, with TF/TF' designed into the cluster processes, better clustering results can be obtained for FKRPkl and QKkl. Based on Gao and Lai's (2010) results, only the first 20 higher weighted keywords were used, and the sets of 20 keywords were denoted as FKRPkl,tf and QKkl,tf, respectively. The clustering results of FKRPkl,tf and QKkl,tf using HAC, FCA+HAC, SOM, and FCA+SVM are shown in Table 4 and denoted as FKRPkl,tfHAC, FKRPkl,tfFCA+HAC, FKRPkl,tfSOM, QKkl,tfHAC, QKkl,tfFCA+HAC, QKkl,tfSOM, and QKkl,tfFCA+SVM, respectively. As shown in Table 4, the clustering results of QKkl,tf are also better than FKRPkl,tf in all cases. For example, the average precision and recall values of QKkl,tfFCA+HAC are 0.5683 and 0.6482, respectively, while the average precision and recall values of FKRPkl,tfFCA+HAC are 0.5102 and 0.5769. Additionally, FCA+HAC outperforms the other methods – HAC, SOM, and FCA+SVM – on both FKRPkl,tf and QKkl,tf.

Table 4. Clustering accuracy based on FKRPkl,tf or QKkl,tf

| Keywords | FKRP | | | Queried Keywords (QK) | | | |
|---|---|---|---|---|---|---|---|
| Clustering | HAC | FCA+HAC | SOM | HAC | FCA+HAC | SOM | FCA+SVM |
| Avg. Precision | 0.318 | 0.5102 | 0.3847 | 0.3528 | 0.5683 | 0.4288 | 0.394 |
| Avg. Recall | 0.3524 | 0.5769 | 0.4133 | 0.373 | 0.6482 | 0.4678 | 0.2499 |

Moreover, from the clustering results of FCA+HAC, the precision value is increased from 0.2848 to 0.5683. In other words, the precision value is almost doubled by using TF'. The recall value is increased from \(QK_{kl,tf}^{FCA+HAC} = 0.3131\) to \(QK_{kl,tf}^{FCA+HAC} = 0.6482\).

As shown in Lai et al.'s (2011) experiments, the average precision values of social tagging and tweets using FKRP are 0.51 and 0.45, respectively. They are all lower than \(FKRP_{kl,tf}^{FCA+HAC}\) and \(QK_{kl,tf}^{FCA+HAC}\) whose average precision values are 0.5102 and 0.5683, respectively. In addition, the average recall value of Lai et al.'s (2011) experiments is 0.0003, which is much smaller than any experimental result shown in this paper.

## 5 Conclusion and Future Works

In this paper, we proposed an FCA+HAC clustering process. The main purposes of the proposed process include (1) taking advantage of both queried keywords and TF' so that better clustering results can be achieved and (2) allowing classification of one blog post into multiple categories. The experiments showed that the use of queried keywords results in better performance than keywords extracted from FKRP in all studied clustering methods. By using TF', the average precision is increased by almost double. Also, the average precision and recall values of \(QK_{kl,tf}^{FCA+HAC}\) are the best.

## References

- 1. U. Bojars, J. G. Breslin, V. Peristeras, G. Tummarello, and S. Decker (2008). Interlinking the Social Web with Semantics. IEEE Intelligent Systems, 23(3), 29-40.
- 2. C. Chang and C. J. Lin (2011). LIBSVM: A library for support vector machines. ACM Transactions on Intelligent Systems and Technology (TIST), v.2 n.3, p.1-27.
- 3. Y. H. Chen, E. J. L. Lu, and M. F. Tsai (2012). Using Queried Keywords or Full-Text Extracted Keywords in Blog Mining? proceedings of International MultiConference of Engineers and Computer Scientists 2012 (IMECS 2012), Hong Kong, 481-485.
- 4. Y. H. Chen, E. J. L. Lu and M. F. Tsai (2013). Finding Information in Blogs: Efficient Keyword Extraction in Blog Mining-Appear in Expert Systems with Applications. Expert Systems with Applications, vol. 41, no. 2, Feb. 2014, pp. 663-670.
- 5. J. L. Elsas, J. Arguello, J. Callan, and J. G. Carbonell (2008). Retrieval and Feedback Models for Blog Feed Search. ACM SIGIR Conference, 347-354.
- 6. J. Gao and W. Lai (2010). Formal Concept Analysis Based Clustering for Blog Network Visualization. International Conference on Advanced Data Mining and Applications, 394-404.
- 7. G. Hope, T. Wang, and S. Barkaati (2007). Convergence of Web 2.0 and Semantic Web: A Semantic Tagging and Searching System for Creating and Searching Blogs. IEEE international Conference on Semantic Computing (ICSC), 201-208.
- 8. A. K. Jain and R. C. Dubes (1998). Algorithms for Clustering Data. Prentice-Hall, Inc., 1988.
- 9. B. J. Jansen, D. L. Booth, and A. Spink (2007). Determining the User Intent of Web Search Engine Queries. Proceedings of the 16th International Conference on World Wide Web, 1149-1150.
- 10. J. C. Jehng, S. Chou, C. Y. Cheng, and J. S. Heh (2011). An Evaluation of the Formal Concept Analysis-Based Document Vector on Document Clustering. International Conference on Computational Science and Its Applications (ICCSA), 207-210.
- 11. N. Johnson (2008). Google on User Intent in Search Results. Search Engine Watch, 2008, available at http://searchenginewatch.com/article/2053806/Google-On-User-Intent-in-Search-Queries.
- 12. S. Kaski, J. Kangas, and T. Kohonen (1998). Bibliography of Self-Organizing Map (SOM) Papers: 1981-1997, Neural Computing Surveys, 1(1), 1-176.
- 13. V. Lai, C. Rajashekar, and W. M. Rand (2011). Comparing Social Tags to Microblogs. IEEE International Conference on Privacy, Security, Risk and Trust, 1830-1833.
- 14. C. Ouyang, X. Yang, X. Li, and Z. Liu (2012). Formal Concept Analysis Support for Web Document Clustering Based on Social Tagging. International Conference on Uncertainty Reasoning and Knowledge Engineering (URKE), 304-307.
- 15. A. Qamra, B. Tseng, and E. Y. Chang (2006). Mining Blog Stories Using Community-based and Temporal Clustering. Proceedings of the 15th ACM International Conference on Information and Knowledge Management, 58-67, 2006.
- 16. M. L. Sbodio and E. Simpson (2009). Tag Clustering with Self Organizing Maps. Hewlett-Packard Development Company, L.P.
- 17. S. Shehata, F. Karray, and M. S. Kamel (2010). An Efficient Concept-Based Mining Model for Enhancing Text Clustering. IEEE Transactions on Knowledge and Data Engineering, 22(10), 1360-1371, 2010.
- 18. A. K. Singh and R. C. Joshi (2010). Clustering of Blogs with Enhanced Semantics. International Journal of Computer Applications 16(7), 12-16, 2010.
- 19. J. Sobel (2010). State of the Blogosphere 2010 Introduction. Technorati, available at http://technorati.com/blogging/article/state-of-the-blogosphere-2010-introduction/.
- 20. G. Srinivas, N. Tandon and V. Varma (2010). A Weighted Tag Similarity Measure Based On A Collaborative Weight Model. International Workshop on Search and Mining User-generated Contents (SMUC), Page 79-86.
- 21. R. Stokes (2010). Ultimate Guide to Pay-Per-Click Advertising. Irvine, CA: Entrepreneur Press.
- 22. M. N. Uddin, T. H. Duong, N. T. Nguyen, X. M. Qi, and G. S. Jo (2013). Semantic Similarity Measures for Enhancing Information Retrieval in Folksonomies. Expert Systems with Application, 40(5), 1645-1653.
- 23. Y. Zhang, K. Gao, B. Zhang, J. Guo, F. Gao, and P. Guo (2009). Clustering Blog Posts Using Tags and Relations in the Blogosphere. International Conference on Information Science and Engineering (ICISE), 817-820.
