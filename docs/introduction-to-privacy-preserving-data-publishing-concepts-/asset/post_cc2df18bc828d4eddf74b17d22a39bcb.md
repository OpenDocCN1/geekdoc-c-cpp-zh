

| Education | Sex | Work_Hrs | Class | # of Recs. |
| :--- | :--- | :--- | :--- | :--- |
| 9th | M | 30 | 0Y3N | 3 |
| 10th | M | 32 | 0Y4N | 4 |
| 11th | M | 35 | 2Y3N | 5 |
| 12th | F | 37 | 3Y1N | 4 |
| Bachelors | F | 42 | 4Y2N | 6 |
| Bachelors | F | 44 | 4Y0N | 4 |
| Masters | M | 44 | 4Y0N | 4 |
| Masters | F | 44 | 3Y0N | 3 |
| Doctorate | F | 44 | 1Y0N | 1 |
| | | Total: | 21Y13N | 34 |

![](img/d26b616af703f079de5d6ddf63d95c83_103_0.png)

interval, numerical attributes have to be treated differently from categorical attributes with taxonomy trees. The following example illustrates how to find an optimal split on a numerical interval.

### Example 6.4

Consider the data in Table 6.8. The table has 34 records in total. Each row represents one or more records with the Class column containing the class frequency of the records represented, Y for “income >50K” and N for “income <=50K.” For example, the third row represents 5 records having Education = 11th, Sex = Male and Work_Hrs = 35. The value 2Y3N in the Class column conveys that 2 records have the class Y and 3 records have the class N. Semantically, this compressed table is equivalent to the table containing 34 rows for each row representing one record.

For the numerical attribute Work_Hrs, the top most value is the full range interval of domain values, [1-99). To determine the split point of [1-99), we evaluate the information gain for the five possible split points for the values 30, 32, 35, 37, 42, and 44. The following is the calculation for the split point at 37:

InfoGain(37) = E(T[|1-99|]) - (\frac{12}{34} \times E(T[|1-37|]) + \frac{22}{34} \times E(T[|37-99|]))
= 0.9597 - (\frac{33}{34} \times 0.6500 + \frac{22}{34} \times 0.5746) = 0.3584.

As InfoGain(37) is highest, we grow the taxonomy tree for Work_Hrs by adding two child intervals, |1-37| and |37-99|, under the interval |1-99|. The taxonomy tree is illustrated in Figure 6.5.

### Case 2: Score for General Data Analysis

Sometimes, the data is shared without a specific task. In this case of general data analysis, we use discernibility cost [213] to measure the data distortion in the anonymous data table. The discernibility cost charges a penalty to each record for being indistinguishable from other records. For each record in an equivalence group qid, the penalty is |T[qid]|. Thus, the penalty for a group is |T[qid]|^2. To minimize the discernibility cost, we choose the specialization v -> child(v) that maximizes the value of Score(v) = sum_qid_s, |T[qid_s]|^2 over all qid_s containing v. The Discernibility Metric (DM) is discussed in Equation 4.4 in Chapter 4.1. Example 6.6 shows the computation of Score(v).

## 6.2.3 Problem Statement

The goal in this Red Cross problem is to transform a given data set T into an anonymous version T' that satisfies a given LKC-privacy requirement and preserves as much information as possible for the intended data analysis task. Based on the information requirements specified by the Red Cross, we define the problems as follows.

**DEFINITION 6.1 Anonymization for data analysis** Given a data table T, a LKC-privacy requirement, and a taxonomy tree for each categorical attribute contained in QID, the anonymization problem for classification analysis is to generalize T on the attributes QID to satisfy the LKC-privacy requirement while preserving as much information as possible for the classification analysis. The anonymization problem for general analysis is to generalize T on the attributes QID to satisfy the LKC-privacy requirement while minimizing the overall discernibility cost.

Computing the optimal LKC-privacy solution is NP-hard. Given a QID, there are (|QID|^L) combinations of decomposed QID_j with maximum size L. For any value of K and C, each combination of QID_j in LKC-privacy is an instance of the (α, k)-anonymity problem with α = C and k = K. Wong et al. [246] have proven that computing the optimal (α, k)-anonymous solution is NP-hard; therefore, computing optimal LKC-privacy is also NP-hard. Below, we provide a greedy approach to efficiently identify a sub-optimal solution.

```
Algorithm 6.3.1 High-Dimensional Top-Down Specialization (HDTDS)
1. Initialize every value in T to the topmost value;
2. Initialize Cut_i to include the topmost value;
3. while some candidate v \in Cut_i is valid do
4. Find the Best specialization from Cut_i;
5. Perform Best on T and update Cut_i;
6. Update Score(x) and validity for x \in Cut_i;
7. end while;
8. Output T and Cut_i.
```

## 6.3 High-Dimensional Top-Down Specialization (HDTDS)

Algorithm 6.3.1 provides an overview of the High-Dimensional Top-Down Specialization (HDTDS) algorithm [17] for achieving LKC-privacy. Initially, all values in QID are generalized to the topmost value in their taxonomy trees, and Cut_i contains the topmost value for each attribute D_i. At each iteration, HDTDS performs the Best specialization, which has the highest Score among the candidates that are valid specializations in Cut_i (Line 4). Then, apply Best to T and update Cut_i (Line 5). Finally, update the Score of the affected candidates due to the specialization (Line 6). The algorithm terminates when there are no more valid candidates in Cut_i. In other words, the algorithm terminates if any further specialization would lead to a violation of the LKC-privacy requirement. An important property of HDTDS is that the LKC-privacy is anti-monotone with respect to a specialization: if a generalized table violates LKC-privacy before a specialization, it remains violated after the specialization because a specialization never increases the |T[qid]| and never decreases the maximum P(s|qid). This anti-monotonic property guarantees that the final solution cut is a sub-optimal solution. HDTDS is a modified version of TDS [96].

### Example 6.5

Consider Table 6.1 with L = 2, K = 2, C = 50%, and QID = {Job, Sex, Age}. The QID_i with maximum size 2 are:

- (QID_1 = {Job}),
- (QID_2 = {Sex}),
- (QID_3 = {Age}),
- (QID_4 = {Job, Sex}),
- (QID_5 = {Job, Age}),
- (QID_6 = {Sex, Age}).

Initially, all data records are generalized to {ANY_Job, ANY_Sex, [1-99)}, and Cut_i = {ANY_Job, ANY_Sex, [1-99)}. To find the Best specialization among the candidates in Cut_i, we compute Score(ANY_Job), Score(ANY_Sex), and Score([1-99)).

A simple yet inefficient implementation of Lines 4-6 is to scan all data records and recompute Score(x) for all candidates in Cut_i. The key to the efficiency of the algorithm is having direct access to the data records to be specialized, and updating Score(x) based on some statistics maintained for candidates in Cut_i, instead of scanning all data records. In the rest of this Chapter 6.3, we explain a scalable implementation and data structures in detail.

### 6.3.1 Find the Best Specialization

Initially, the algorithm computes the Score for all candidates x in Cut_i. For each subsequent iteration, information needed to calculate Score comes from the update of the previous iteration (Line 7). Finding the best specialization Best involves at most |Cut_i| computations of Score without accessing data records. The procedure for updating Score will be discussed in Chapter 6.3.3.

### Example 6.6

Continue from Example 6.5. We show the computation of Score(ANY_Job) for the specialization

ANY_Job -> {Blue-collar, White-collar}.

For general data analysis, Score(ANY_Job) = 6^2 + 5^2 = 61. For classification analysis,

E[T[ANY_Job]] = -6/11 x log2 6/11 - 5/11 x log2 5/11 = 0.994
E[T[Blue-collar]] = -6/6 x log2 6/6 - 0 x log2 0 = 0.6499
E[T[White-collar]] = -5/5 x log2 5/5 - 0 x log2 0 = 0.0
InfoGain(ANY_Job) = E[T[ANY_Job]] - (6/11 x E[T[Blue-collar]] + 5/11 x E[T[White-collar]]) = 0.6396
Score(ANY_Job) = InfoGain(ANY_Job) = 0.6396.

![](img/d26b616af703f079de5d6ddf63d95c83_107_0.png)

### FIGURE 6.6: The TIPS data structure

### 6.3.2 Perform the Best Specialization

Consider a specialization $Best \rightarrow child(Best)$, where $Best \in D_i$ and $D_i \in QID$. First, we replace $Best$ with $child(Best)$ in Cut_i. Then, we need to retrieve $T[Best]$, the set of data records generalized to $Best$, to tell the child value in $child(Best)$ for individual data records. A data structure, called *Taxonomy Indexed PartitionS* (*TIPS*) [96], is employed to facilitate this operation. This data structure is also crucial for updating $Score(x)$ for candidates $x$. The general idea is to group data records according to their generalized records on $QID$.

### **DEFINITION 6.2 TIPS**

Taxonomy Indexed PartitionS (TIPS) is a tree structure with each node representing a generalized record over $QID$, and each child node representing a specialization of the parent node on exactly one attribute. Stored with each leaf node is the set of data records having the same generalized record, called a *leaf partition*. For each $x$ in Cut_i, $P_x$ denotes a leaf partition whose generalized record contains $x$, and $Link_x$ denotes the link of all $P_x$, with the head of $Link_x$ stored with $x$.

At any time, the generalized data is represented by the leaf partitions of TIPS, but the original data records remain unchanged. $Link_x$ provides a direct access to $T[x]$, the set of data records generalized to the value $x$. Initially, TIPS has only one leaf partition containing all data records, generalized to the topmost value on every attribute in $QID$. In each iteration, we perform the best specialization $Best$ by refining the leaf partitions on $Link_{Best}$.

**Updating TIPS:** The algorithm refines each leaf partition $P_{Best}$ found on $Link_{Best}$ as follows. For each value $c$ in $child(Best)$, a child partition $P_c$ is created under $P_{Best}$, and data records in $P_{Best}$ are split among the child partitions: $P_c$ contains a data record in $P_{Best}$ if $c$ generalizes the correspond-

