
the performance of two algorithms, PPS+ and TEM-SES. PPS+ is an extended algorithm of PPS ([8]) and is designed for addressing the same problem. Each experimental value is the average value from 10 times repeated experiments. We vary two user-specified thresholds (i.e. minimum support and maximum time duration) to observe the performances of our proposed algorithms.

Figure 5 shows the execution time and memory consumption under varied minimum utility thresholds when the maximum time duration is set to seven. As shown in Figure 5, TEM-SES runs faster than PPS+ over 2.5 times when the minimum support threshold is less than 20%. In addition, PPS+ generates many non-target episodes and the memory consumption of PPS+ is quickly increased when minimum utility threshold is less than 20%. Moreover, Figure 6 shows the execution time and memory consumption under different maximum time durations. By the observations, TEM-SES runs faster than and has a well memory overhead with PPS+.

| Parameter | Description | Default value |
|---|---|---|
| D | The number of time points in the complex event sequence | 1000 |
| N | The number of event types | 80 |
| T | Average number of simultaneous events | 8 |
| E | Number of frequent episodes | 50 |
| L | Average length of episodes | 3 |
| S | Average support | 4% |

![](img/207b1156b3e1975e9436d1783250becc_541_0.png)

Fig. 5. Comparisons of the algorithms under different minimum support thresholds

![](img/207b1156b3e1975e9436d1783250becc_541_1.png)

Fig. 6. Comparisons of the algorithms under different Maximum time durations

## 5 Conclusion and Future Work

In this paper, we proposed a novel framework for discovering frequent target episodes from complex event sequences, which has not been explored so far. In the proposed framework, we take the users' interested special type of episodes into consideration for mining target episodes. Experimental results show that the proposed TEM-SES algorithm significantly outperforms PPS+ (which was extended from the state-of-the-art algorithm) in terms of execution time and memory consumption.

Although this is the first work in addressing the problem of frequent target episode mining, there leaves still ample room for exploration in the future work. For example, this work only took into account serial episodes containing simultaneous events and did not consider different types of episode such as injective episodes, parallel or closed episodes, and so on. In addition, we also plan to apply the designed framework for making effective prediction models on real-world applications.

## References

- 1. Agrawal, R. and Srikant, R.: Fast algorithms for mining association rules. In: 20th International Conference on Very Large Data Bases (VLDB), pp. 487-499, San Francisco (1994)
- 2. Casas-Garriga, G.: Discovering unbounded episodes in sequential data. In: 7th European Conference on Principles and Practice of Knowledge Discovery in Databases (PKDD), pp. 83-94, Croatia (2003)
- 3. Garofalakis, M., Rasti, N. R., and Shim, K.: Spirit: Sequential pattern mining with regular expression of constraints. IEEE Transactions on Knowledge and Data Engineering, 14(3), 530-552 (2002)
- 4. Huang, K.-Y., and Chang, C.-H.: Efficient mining of frequent episodes from complex sequences. Information Systems, 33, 96-114 (2008)
- 5. Hwang, K., Cai, M., Chen, Y., and Qin, M.: Hybrid intrusion detection with weighted signature generation over anomalous Internet episodes. IEEE Transactions on Dependable and Secure Computing, 41-55 (2007)
- 6. Laxman, S., Sastry, P. S., and Unnikrishnan, K. P.: A fast algorithm for finding frequent episodes in event streams. In: 13th international conference on Knowledge discovery and data mining (KDD), pp. 410-419, New York (2007)
- 7. Luo, J. and Bridges, S. M.: Mining fuzzy association rules and fuzzy frequency episodes for intrusion detection. International Journal of Intelligent Systems, 15(8), 205-214 (2000)
- 8. Ma, X., Pang, H., and Tan, K. L.: Finding constrained frequent episodes using minimal occurrences. In: 4th IEEE International Conference on Data Mining (ICDM), pp. 471-474, Brighton (2004)
- 9. Mannila, H., Toivonen, H., and Verkamo, A. I.: Discovering frequent episodes in event sequences. Data Mining and Knowledge Discovery (DMKD), 1(3), 259-289 (1997)
- 10. Lin, Y.-F., Shie, H.-H., Yang, Y.-C., and Tseng, Vincent S.: Design of a Real-Time and Continuous-based Framework for Care Recommendation. International Journal of Environmental Research and Public Health (IJERPH), 11(4), 4262-4279 (2014)
- 11. Pei, J., Han, J., Mortazavi-Asl, B., Pinto, H., Chen, Q., Dayal, U., and Hsu, M.-C.: Prefixspan: Mining sequential patterns efficiently by prefix-projected pattern growth. In 17th International Conference on Data Engineering (ICDE), pp. 215-226, Heidelberg (2001)
- 12. Wu, C.-W., Lin, Y.-F., Ya, P. S., and Tseng, Vincent S.: Mining high utility episodes in complex event sequences. In 19th International conference on Knowledge discovery and data mining (KDD), pp. 536-544, Chicago (2013)
- 13. Zhu, H., Wang, P., He, X., Li, Yi., Wang, W., and Shi, B.: Efficient episode mining with minimal and non-overlapping occurrences. In: 10th IEEE International Conference on Data Mining (ICDM), pp. 1211-1216, Sydney (2010)

## A Graph Structure-based Asset Retrieval System

Jia-Ling Koh¹, Chia-Jung Chiang², Seng-Chih Chiu¹, Yi-Chi Huang², Shao-Chun Peng¹,
Sz-Han Wang¹, Te-Yu Liu¹, Hui-Hsi Hsieh¹, Chien Lin³, and Arbee L.P. Chen²
¹Department of Information Science and Computer Engineering,
National Taiwan Normal University
²Department of Computer Science, National Chengchi University
³Institute for Information Industry
¹alpchen@cs.nccu.edu.tw

Abstract. Retrieving assets for reuse is often a laborious, time-consuming, and
difficult task because asset information cannot be effectively maintained. In this
study, an asset searching technology was developed by using the graph
structures and attributes. (1) The searching strategy based on graph structure
primarily considers the structural relationships between assets to evaluate the
similarity between asset graphs and the query. (2) The searching strategy based
on attributes uses graph structures for fast retrievals, and performs string
matching on the asset documents of the graph matching results to determine the
degree of similarity between an asset solution and the query according to their
content descriptions and attributes. To combine the matching results of both the
structures and attributes, this study developed an overall similarity evaluation
and ranking mechanism to research and identify the asset solutions that most
similar to the query requirement. This study provides a comprehensive asset
similarity evaluation method, which can improve the effectiveness of searching
assets and usability of asset resources.

Keywords: asset database application, information retrieval, graph search.

## 1 Introduction

In recent years, enterprises have developed various information systems (ISs) based
on the experiences gained during business planning, sales planning, IS research and
development, and information services. Based on the knowledge and experiences
attained during the process of IS development and project execution, IS developers
have continuously established relevant assets to facilitate the subsequent reuse of
these developed results, such as standard operating procedures for information
services, business proposal templates, and IS libraries. For newly established assets,
finding the related existing assets is often a laborious, time-consuming, and
challenging task. Numerous reusable assets are thus difficult to identify, which
endangers the assets isolation [6][7]. In order to quickly respond to various customer
requirements, enterprises must establish a set of effective asset management
mechanism to continually accumulate, manage, and utilize existing assets for
providing effective, reusable, and extensible solutions. Besides, to prevent asset
isolation and enhance the reusability of asset information, a comprehensive asset
retrieval system must be able to provide complete similarity evaluation based on both
structures and attributes, instead of merely retrieving asset documents based on
keywords [11].
