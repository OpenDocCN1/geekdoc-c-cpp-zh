```
Algorithm 10.2.6 BCF-Anonymizer
Input: R1, R2 = T1 U T2, k, a taxonomy for each Aj in QID.
Output: a BCF-anonymized R2.
1: generalize every value for Aj in QID in R2 to ANY;
2: let candidate list = UCut2j, containing all ANY;
3: sort candidate list by Score in descending order;
4: while the candidate list is not empty do
5:   if the first candidate w in candidate list is valid then
6:     specify w into w1, ..., wn in R2;
7:     compute Score for all wi;
8:     remove w from UCut2j and the candidate list;
9:     add w1, ..., wn to UCut2j and the candidate list;
10:    sort the candidate list by Score in descending order;
11:  else
12:    remove w from the candidate list;
13:  end if
14: end while
15: output R2 and UCut2j;
```

increasing in this specialization process. Therefore, all further specializations can be pruned once any of the above requirements are violated.

# THEOREM 10.5

Each of FA, CA and BA is non-increasing with respect to a specialization on R2.

According to Theorem 10.5, if the most generalized R2 does not satisfy FA >= k, CA >= k, and BA >= k, no generalized R2 does. Therefore, we can first check if the most generalized R2 satisfies this requirement before searching for a less generalized R2 satisfying the requirement.

# COROLLARY 10.1

For a given requirement on BCF-anonymity, there exists a generalized R2 that satisfies the requirement if and only if the most generalized R2 does. ■

Below, we study the general idea of an efficient algorithm for producing a locally maximal specialized R2.

Finding an optimal BCF-anonymized R2 is NP-hard. BCF-anonymizer, summarized in Algorithm 10.2.6, aims at producing a maximally specialized (suboptimal) BCF-anonymized R2 which any further specialization leads to a violation. It starts with the most generalized R2. At any time, R2 contains the generalized records of T1 U T2 and Cut2j gives the generalization cut for