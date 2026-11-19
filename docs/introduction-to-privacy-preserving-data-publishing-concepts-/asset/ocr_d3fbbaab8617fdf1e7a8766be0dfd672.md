# 14.2.2 Anonymization Algorithm for LKC-Privacy

Given a trajectory data table T, the first step is to identify all sequences that violate the given LKC-privacy requirement. Chapter 14.2.2.1 describes a method to identify violating sequences efficiently. Chapter 14.2.2.2 presents a greedy algorithm to eliminate the violating sequences with the goal of preserving as many maximal frequent sequences as possible.

# 14.2.2.1 Identifying Violating Sequences

An adversary may use any sequence with length not greater than L as background knowledge to launch a linkage attack. Thus, any non-empty sequence q with |q| <= L in T is a violating sequence if its group T(q) does not satisfy condition 1, condition 2, or both in LKC-privacy in Definition 14.1.

# DEFINITION 14.4 Violating sequence

Let q be a sequence of a path in T with |q| <= L. q is a violating sequence with respect to a LKC-privacy requirement if (1) q is non-empty, and (2) |T(q)| < K or P(s|q) > C for any sensitive value s ∈ S.

# Example 14.2

Let L = 2, K = 2, C = 50%, and S = {AIDS}. In Table 14.1, a sequence q1 = (b2 → c4) is a violating sequence because |T(q1)| = 1 < K. A sequence q2 = (b2 → f6) is a violating sequence because P(AIDS|q2) = 67% > C. However, a sequence q3 = (b2 → c5 → f6 → c7) is not a violating sequence even if |T(q3)| = 1 < K and P(AIDS|q3) = 100% > C because |q3| > L.

A trajectory data table satisfies a given LKC-privacy requirement, if all violating sequences with respect to the privacy requirement are removed, because all possible channels for record and attribute linkages are eliminated. A naive approach is to first enumerate all possible violating sequences and then remove them. This approach is infeasible because of the huge number of violating sequences. Consider a violating sequence q, denoted by q', in the data table T is also a violating sequence because |T(q')| <= |T(q)| < K.

Another inefficient and incorrect approach to achieve LKC-privacy is to ignore the sequences with size less than L and assume that if a table T satisfies LKC-privacy, then T satisfies L'KC-privacy where L' < L. Unfortunately, this monotonic property with respect to L does not hold in LCK-privacy.

# THEOREM 14.4.1

LKC-privacy is not monotonic with respect to adversary's knowledge L.