![](bbox=[0.05, 0.08, 0.95, 0.34])

# FIGURE 6.3: Taxonomy trees and QIDs

thresholds and S is a set of sensitive values specified by the data holder (the hospital). LKC-privacy bounds the probability of a successful record linkage to be \(\le 1/K\) and the probability of a successful attribute linkage to be \(\le C\), provided that the adversary's prior knowledge does not exceed L values.

# **Example 6.2**

Table 6.2 shows an example of an anonymous table that satisfies (2, 2, 50%)-privacy, where L = 2, K = 2, and C = 50%, by generalizing all the values from Table 6.1 according to the taxonomies in Figure 6.3 (ignore the dashed curve for now). Every possible value of QID_j with maximum length 2 in Table 6.2 (namely, QID_1, QID_2, and QID_3 in Figure 6.3) is shared by at least 2 records, and the confidence of inferring the sensitive value Transgender is not greater than 50%. In contrast, enforcing the traditional 2-anonymity will require further generalization. For example, in order to make (Professional, M, [30-60]) satisfy traditional 2-anonymity, we need to further generalize [30-60] and [30-60) to [1-60), resulting in much higher utility loss.

# **Information needs:**

The Red Cross BTS wants to perform two types of data analysis on the blood transfusion data collected from the hospitals. First, it wants to employ the surgery information as training data for building a classification model on blood transfusion. Second, it wants to obtain some general count statistics.

One frequently raised question is: To avoid the privacy concern, why does not the hospital simply release a classifier or some statistical information to the Red Cross? The Red Cross wants to have access to the blood transfusion data, not only the statistics, from the hospitals for several reasons. First, the practitioners in hospitals and the Government Health Agency have no expertise and interest in doing the data mining. They simply want to share the