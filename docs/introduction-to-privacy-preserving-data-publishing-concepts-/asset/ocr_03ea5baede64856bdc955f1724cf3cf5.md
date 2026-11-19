![](bbox=[0.08, 0.08, 0.92, 0.21])

FIGURE 11.5: The TIPS after the first specialization

![](bbox=[0.08, 0.25, 0.92, 0.4])

FIGURE 11.6: The TIPS after the second specialization

# **Example 11.4**

Consider Table 11.1 and the joint anonymity requirement:
$({QID}_1 = \{Sex, Job\}, 4), ({QID}_2 = \{Sex, Salary\}, 11))$.
Initially,
$T_j = \{(ANY\_Sex, ANY\_Job, [1-99])\}$
and
$U Cut_a = \{ANY\_Sex, ANY\_Job, [1-99]\}$,
and all specializations in $U Cut_t$ are candidates. To find the candidate, Party A computes $Score(ANY\_Sex)$, and Party B computes $Score(ANY\_Job)$ and $Score([1-99])$.

Algorithm 11.2.7 makes no claim on efficiency. In a straightforward method, Lines 3, 7, and 11 require scanning all data records and recomputing Score for all candidates in $U Cut_t$. The key to the efficiency of the algorithm is directly accessing the data records to be specialized, and updating $Score$ based on some statistics maintained for candidates in $U Cut_t$, instead of accessing data records. Below, we briefly describe the key steps: find the winner candidate (Lines 4-5), perform the winning specialization (Lines 7-11), and update the score and status of candidates (Line 14). For Party A (or Party B), a local attribute refers to an attribute from $T_a$ (or $T_b$), and a local specialization refers to that of a local attribute. Refer to [172] for details.