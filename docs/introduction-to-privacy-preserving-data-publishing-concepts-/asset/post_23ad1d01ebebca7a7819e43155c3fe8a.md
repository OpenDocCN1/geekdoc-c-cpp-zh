
## 14.2.2 Anonymization Algorithm for LKC-Privacy

Given a trajectory data table T, the first step is to identify all sequences that violate the given LKC-privacy requirement. Chapter 14.2.2.1 describes a method to identify violating sequences efficiently. Chapter 14.2.2.2 presents a greedy algorithm to eliminate the violating sequences with the goal of preserving as many maximal frequent sequences as possible.

### 14.2.2.1 Identifying Violating Sequences

An adversary may use any sequence with length not greater than L as background knowledge to launch a linkage attack. Thus, any non-empty sequence q with |q| <= L in T is a violating sequence if its group T(q) does not satisfy condition 1, condition 2, or both in LKC-privacy in Definition 14.1.

### DEFINITION 14.4 Violating sequence

Let q be a sequence of a path in T with |q| <= L. q is a violating sequence with respect to a LKC-privacy requirement if (1) q is non-empty, and (2) |T(q)| < K or P(s|q) > C for any sensitive value s ∈ S.

### Example 14.2

Let L = 2, K = 2, C = 50%, and S = {AIDS}. In Table 14.1, a sequence q1 = (b2 -> c4) is a violating sequence because |T(q1)| = 1 < K. A sequence q2 = (b2 -> f6) is a violating sequence because P(AIDS|q2) = 67% > C. However, a sequence q3 = (b2 -> c5 -> f6 -> c7) is not a violating sequence even if |T(q3)| = 1 < K and P(AIDS|q3) = 100% > C because |q3| > L.

A trajectory data table satisfies a given LKC-privacy requirement, if all violating sequences with respect to the privacy requirement are removed, because all possible channels for record and attribute linkages are eliminated. A naive approach is to first enumerate all possible violating sequences and then remove them. This approach is infeasible because of the huge number of violating sequences. Consider a violating sequence q, denoted by q', in the data table T is also a violating sequence because |T(q')| <= |T(q)| < K.

Another inefficient and incorrect approach to achieve LKC-privacy is to ignore the sequences with size less than L and assume that if a table T satisfies LKC-privacy, then T satisfies L'KC-privacy where L' < L. Unfortunately, this monotonic property with respect to L does not hold in LKC-privacy.

### THEOREM 14.4.1

LKC-privacy is not monotonic with respect to adversary's knowledge L.

### PROOF

To prove that LKC-privacy is not monotonic with respect to L, it is sufficient to prove that one of the conditions of LKC-privacy in Definition 14.1 is not monotonic.

Condition 1: Anonymity threshold K is monotonic with respect to L. If L' <= L and C = 100%, a data table T satisfying LKC-privacy must satisfy L'KC-privacy because |T(q)| >= |T(q)| >= k, where q' is subsequence of q.

Condition 2: Confidence threshold C is not monotonic with respect to L. If q is a non-violating sequence with P(s|q) <= C and |T(q)| >= K, its subsequence q' may or may not be a non-violating sequence. We use a counter example to show that P(s|q') <= P(s|q) <= C does not always hold. In Table 14.4, the sequence q = (a1 -> b2 -> c3) satisfies P(AIDS|q) = 50% <= C. However, its subsequence q' = (a1 -> b2) does not satisfy P(AIDS|q') = 100% > C.

To satisfy condition 2 in Definition 14.1, it is insufficient to ensure that every sequence q with only length L in T satisfies P(s|q) <= C. Instead, we need to ensure that every sequence q with length not greater than L in T satisfies P(s|q) <= C. To overcome this bottleneck of violating sequence enumeration, the insight is that there exists some "minimal" violating sequences among the violating sequences, and it is sufficient to achieve LKC-privacy by removing only the minimal violating sequences.

### DEFINITION 14.5 Minimal violating sequence

A violating sequence q is a minimal violating sequence (MVS) if every proper subsequence of q is not a violating sequence.

### Example 14.3

In Table 14.1, given L = 3, K = 2, C = 50%, S = {AIDS}, the sequence q = (b2 -> d3) is a MVS because (b2) and (d3) are not violating sequences.

The sequence q = (b2 -> d3 -> c4) is a violating sequence but not a MVS because its subsequence (b2 -> d3) is a violating sequence.

Every violating sequence is either a MVS or it contains a MVS. Thus, if T contains no MVS, then T contains no violating sequences.

### Observation 14.2.1

A trajectory data table T satisfies LKC-privacy if and only if T contains no MVS.

### Table 14.4: Counter example for monotonic property

| ID | Path | Diagnosis | ... |
|---|---|---|---|
| 1 | (a1 -> b2) | AIDS | ... |
| 2 | (a1 -> b2 -> c3) | AIDS | ... |
| 3 | (a1 -> b2 -> c3) | Fever | ... |

```
Algorithm 14.2.13 MVS Generator
Input: Raw trajectory data table T
Input: Thresholds L, K, and C
Input: Sensitive values S
Output: Minimal violating sequence V(T)
1: X1 <- set of all distinct pairs in T;
2: i = 1;
3: while i <= L or Xi != empty do
4: Scan T to compute T(q) and P(s|q), for vq in Xi, vs in S;
5: for vq in Xi, where T(q) > 0 do
6: if |T(q)| < K or P(s|q) > C then
7: Add q to Vi;
8: else
9: Add q to Wi;
10: end if
11: end for
12: X_{i+1} <- Wi x Wi;
13: for vq in X_{i+1} do
14: if q is a super sequence of any v in Vi then
15: Remove q from X_{i+1};
16: end if
17: end for
18: i++;
19: end while
20: return V(T) = V1 U ... U V_{i-1};
```

Next, we present an algorithm to efficiently identify all MVS in T with respect to a LKC-privacy requirement. Based on Definition 14.5, we generate all MVS of size i + 1, denoted by V_{i+1}, by incrementally extending a non-violating sequence of size i, denoted by Wi, with an additional pair.

Algorithm 14.2.13 presents a method to efficiently generate all MVS. Line 1 puts all the size-1 sequences, i.e., all distinct pairs, as candidates X1 of MVS. Line 4 scans T once to compute |T(q)| and P(s|q) for each sequence q in X1 and for each sensitive value s in S. If the sequence q violates the LKC-privacy requirement in Line 6, then we add q to the MVS set Vi (Line 7); otherwise, add q to the non-violating sequence set Wi (Line 9) for generating the next candidate set X_{i+1}, which is a self-join of Wi (Line 12). Two sequences q_a = (<loc_1^t1> -> ... -> (<loc_t^t1>) and q_b = (<loc_1^t2> -> ... -> (<loc_t^t2>) in Wi can be joined only if the first i - 1 pairs of q_a and q_b are identical and t_i^1 < t_i^2. The joined sequence is (<loc_1^t1> -> ... -> (<loc_t^t1>) -> (<loc_t^t2>). Lines 13-17 remove a candidate q from X_{i+1} if q is a super sequence of any sequence in Vi, because any proper subsequence of a MVS cannot be a violating sequence. The set of MVS, denoted by V(T), is the union of all Vi.

### Example 14.4

Consider Table 14.1 with L = 2, K = 2, C = 50%, and S = {AIDS}.

```
$X_1 = \{b2, d3, c4, c5, f6, c7, c8\}$.
```

After scanning T, we divide X1 into V1 = \(\emptyset\) and

```
$W_1 = \{b2, d3, c4, c5, f6, c7, c8\}$.
```

Next, from W1 we generate the candidate set

```
$X_2 = \{b2d3, b2c4, b2c5, b2f6, b2c7, b2c8, d3c4, d3c5, d3f6, d3c7, d3c8, c4c5, c4f6, c4c7, c4c8, c5f6, c5c7, c5c8, f6c7, f6c8, c7c8\}$.
```

We scan T again to determine

```
$V_2 = \{b2d3, b2c4, b2f6, c4c7, c4c8\}$.
```

We do not further generate X5 because L = 2.

### 14.2.2.2 Eliminating Violating Sequences

We present a greedy algorithm to transform the raw trajectory data table T to an anonymous table T' with respect to a given LKC-privacy requirement by a sequence of suppressions. In each iteration, the algorithm selects a pair p for suppression based on a greedy selection function. In general, a suppression on a pair p in T increases privacy because it removes minimal violating sequences (MVS), and decreases data utility because it eliminates maximal frequent sequences (MFS) in T. Therefore, we define the greedy function, Score(p), to select a suppression on a pair p that maximizes the number of MVS removed but minimizes the number of MFS removed in T. Score(p) is defined as follows:

```
$Score(p) = \frac{PrivGain(p)}{UtilityLoss(p) + 1}$ (14.1)
```

where PrivGain(p) and UtilityLoss(p) are the number of minimal violating sequences (MVS) and the number of maximal frequent sequences (MFS) containing the pair p respectively. A pair p may not belong to any MFS, resulting in |UtilityLoss(p)| = 0. To avoid dividing by zero, we add 1 to the denominator. The pair p with the highest Score(p) is called the winner pair, denoted by w.

Algorithm 14.2.14 summarizes the anonymization algorithm that removes all MVS. Line 1 calls Algorithm 14.2.13 to identify all MVS, denoted by V(T), and then builds a MVS-tree with a PG table that keeps track of the PrivGain of all candidate pairs for suppressions. Line 2 calls a maximal frequent sequence mining algorithm (see Chapter 14.2.2.3) to identify all MFS, denoted by U(T), and then builds a MFS-tree with a ULL table that keeps track of the UtilityLoss of all candidate pairs. At each iteration in Lines 3-9, the algorithm selects the winner pair w that has the highest Score(w) from
