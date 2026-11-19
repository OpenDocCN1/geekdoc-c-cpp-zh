InfoGain(37) = E(T[|1-99|]) - (\frac{12}{34} \times E(T[|1-37|]) + \frac{22}{34} \times E(T[|37-99|]))
= 0.9597 - (\frac{33}{34} \times 0.6500 + \frac{22}{34} \times 0.5746) = 0.3584.

As InfoGain(37) is highest, we grow the taxonomy tree for Work.Hrs by adding two child intervals, |1-37| and |37-99|, under the interval |1-99|. The taxonomy tree is illustrated in Figure 6.5.

# Case 2: Score for General Data Analysis

Sometimes, the data is shared without a specific task. In this case of general data analysis, we use discernibility cost [213] to measure the data distortion in the anonymous data table. The discernibility cost charges a penalty to each record for being indistinguishable from other records. For each record in an equivalence group qid, the penalty is |T[qid]|. Thus, the penalty for a group is |T[qid]|^2. To minimize the discernibility cost, we choose the specialization v -> child(v) that maximizes the value of Score(v) = sum_qid_s, |T[qid_s]|^2 over all qid_s containing v. The Discernibility Metric (DM) is discussed in Equation 4.4 in Chapter 4.1. Example 6.6 shows the computation of Score(v).

# 6.2.3 Problem Statement

The goal in this Red Cross problem is to transform a given data set T into an anonymous version T' that satisfies a given LKC-privacy requirement and preserves as much information as possible for the intended data analysis task. Based on the information requirements specified by the Red Cross, we define the problems as follows.

**DEFINITION 6.1 Anonymization for data analysis** Given a data table T, a LKC-privacy requirement, and a taxonomy tree for each categorical attribute contained in QID, the anonymization problem for classification analysis is to generalize T on the attributes QID to satisfy the LKC-privacy requirement while preserving as much information as possible for the classification analysis. The anonymization problem for general analysis is to generalize T on the attributes QID to satisfy the LKC-privacy requirement while minimizing the overall discernibility cost.

Computing the optimal LKC-privacy solution is NP-hard. Given a QID, there are (|QID|^L) combinations of decomposed QID_j with maximum size L. For any value of K and C, each combination of QID_j in LKC-privacy is an instance of the (α, k)-anonymity problem with α = C and k = K. Wong et al. [246] have proven that computing the optimal (α, k)-anonymous solution is NP-hard; therefore, computing optimal LKC-privacy is also NP-hard. Below, we provide a greedy approach to efficiently identify a sub-optimal solution.