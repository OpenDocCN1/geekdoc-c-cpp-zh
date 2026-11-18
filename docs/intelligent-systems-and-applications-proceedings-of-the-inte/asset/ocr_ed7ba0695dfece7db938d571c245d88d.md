in Eq. (1), where \( t_{ugk} \) represents a single datum access time, for a single run \( t_{gk} \) stands for measured total time for a specific data size at a certain database, and \( N_{ih} \) means a specific data size. In Eq. (2), \( \bar{t}_{ug} \) represents average time of a single datum access and \( w_j \) stands for the respective weight factors for \( t_{ug} \). A normalized performance index for a specific database at a certain test can be obtained as shown in Eq. (3), where \( \overline{PI_j} \) represents normalized performance index. After that, we have evaluated the weighted average of normalized performance index and it turned out to be the performance index [17] for each database as shown in Eq. (4), where \( PI_j \) represents performance index, \( SF_1 \) stands for scale factor #1, \( W_k \) is the respective weight and \( \overline{PI_{jk}} \) means a normalized performance index. In order to assess the cost effectiveness evaluation, we need to calculate total cost of ownership [18] in Eq. (5), where \( HC_c \) presents hardware cost, \( S_s \) stands for software cost, \( RCAW_c \) means repairing cost after the warranty, \( DTC_c \) is down-time cost, and \( EUC_c \) explains extra upgrade cost. C-P ratio has been introduced here to do the assessment in Eq. (6), where \( CP_g \) is C-P ratio, \( SF_2 \) stands for scale factor #2, and \( TCO_{jg} \) means total cost of ownership.

\( t_{ugk} = \frac{t_{gk}}{N_{ih}}, where \ i=1,2,...,l, j=1,2,...,m, k=1,2,...,n \)

\( \bar{t}_{jg} = \sum_{i=1}^{l} w_i \cdot t_{ug}, where \ j=1,2,...,m, k=1,2,...,n, \sum_{i=1}^{l} w_i = 1 \)

\( \overline{PI_j} = \frac{\frac{1}{\bar{t}_{jg}}}{MAX_{h=1,2,...,m} \left( \frac{1}{\bar{t}_{hg}} \right)}, where \ j=1,2,...,m, k=1,2,...,n \)

\( PI_j = SF_1 \cdot \left( \sum_{k=1}^{n} W_k \cdot \overline{PI_{jk}} \right), where \ j=1,2,...,m, k=1,2,...,n, SF_1 = 10^4, \sum_{k=1}^{n} W_k = 1 \)

\( TCO_{jg} = \sum_{p} HC_p + \sum_{s} S_s + \sum_{c} RCAW_c + \sum_{d} DTC_d + \sum_{e} EUC_e, where \ j=1,2,...,m, g=1,2,...,o \)

\( CP_{jg} = SF_2 \cdot \frac{PI_j}{TCO_{jg}}, where \ j=1,2,...,m, g=1,2,...,o, SF_2 = 10^4 \)

# 4 Experimental Results and Discussion

# 4.1 Data Transfer and Data Integrity Checking

In regard to implementation procedure as shown in Fig. 1, which indicated data transfer from HDFS to HBase and/or from HBase to Solr, there are risks of losing data data during the transition. We have to verify the data integrity in HBase inner table and the amount of input documents in Solr. For examining HBase, we checked inner