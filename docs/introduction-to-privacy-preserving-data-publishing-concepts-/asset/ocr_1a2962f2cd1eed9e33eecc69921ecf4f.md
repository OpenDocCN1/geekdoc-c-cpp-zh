```
Algorithm 6.3.1 High-Dimensional Top-Down Specialization (HDTDS)
1. Initialize every value in T to the topmost value;
2. Initialize Cut_i to include the topmost value;
3. while some candidate v \in U Cut_i is valid do
4. Find the Best specialization from U Cut_i;
5. Perform Best on T and update U Cut_i;
6. Update Score(x) and validity for x \in U Cut_i;
7. end while;
8. Output T and U Cut_i.;
```

# 6.3 High-Dimensional Top-Down Specialization (HDTDS)

Algorithm 6.3.1 provides an overview of the High-Dimensional Top-Down Specialization (HDTDS) algorithm [17] for achieving LKC-privacy. Initially, all values in QID are generalized to the topmost value in their taxonomy trees, and Cut_i contains the topmost value for each attribute D_i. At each iteration, HDTDS performs the Best specialization, which has the highest Score among the candidates that are valid specializations in U Cut_i (Line 4). Then, apply Best to T and update U Cut_i (Line 5). Finally, update the Score of the affected candidates due to the specialization (Line 6). The algorithm terminates when there are no more valid candidates in U Cut_i. In other words, the algorithm terminates if any further specialization would lead to a violation of the LKC-privacy requirement. An important property of HDTDS is that the LKC-privacy is anti-monotone with respect to a specialization: if a generalized table violates LKC-privacy before a specialization, it remains violated after the specialization because a specialization never increases the |T[qid]| and never decreases the maximum P(s|qid). This anti-monotonic property guarantees that the final solution cut is a sub-optimal solution. HDTDS is a modified version of TDS [96].

# Example 6.5

Consider Table 6.1 with L = 2, K = 2, C = 50%, and QID = {Job, Sex, Age}. The QID_i with maximum size 2 are:

+   (QID_1 = {Job}),
+   (QID_2 = {Sex}),
+   (QID_3 = {Age}),