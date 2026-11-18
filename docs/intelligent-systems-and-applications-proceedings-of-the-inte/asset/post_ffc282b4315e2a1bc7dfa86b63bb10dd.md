
end if
if (n = 3) then
    swap (s[1]..s[2], s[3]);
end if
if (n = 2) then
    swap (s[1], s[2]);
end if
normalized s;
count = count + 1;
end if
3. /* Output */
    d_sort(s) = count;
    Output d_sort(s)

In the following, we analyze the time complexity of Algorithm 1. Clearly, the cost of step 1 is O(n) time. The other steps can also be done in constant time. Therefore, the total cost of Algorithm 1 is O(n) time.

## Theorem 2. The sorting by prefix block-interchanges on binary strings can be solved by a linear-time algorithm.

## 4 Prefix block-interchange distance on binary strings

We formally define the prefix block-interchange distance problem as follows.

### Prefix block-interchange distance problem

Input: Two strings s and t.
Output: Minimum number d(s, t) of PBIs that transform s into t.

For example, given a string s = 0323141 and a string t = 4231031, the minimum number of PBI d(s, t) = 1. Note that if two given strings s and t are not compatible, then d(s, t) is infinite. Hence, in this section, we assume that the given strings s and t are compatible and we will show that computing their PBI distance is NP-hard on two binary strings.

To prove the computation of the PBI distance of two binary strings is NP-hard, we consider its decision problem, called Binary-PBD problem, and show that a known NP-complete problem, called 3-Partition problem [5], can be reduced to the Binary-PBD problem.

### Binary-PBD problem (abbreviated 2PBD problem)

Input: Two compatible binary strings s and t and a bound B \in Z^+.
Question: Is (s, t) \le B ?

### 3-Partition problem (abbreviated 3P problem)

Input: A set A = {a_1, a_2, ..., a_{3k}} of positive integers and a number N \in Z^+, where element a_i satisfies N/4 < a_i < N/2 for each i = 1, ..., 3k and \sum_{i=1}^{3k} a_i = kN.

Question: Can A be partitioned into k disjoint triplet sets A1, A2, ..., Ak such that \(\sum_{a_i \in A_j} a_i = N\) for each j = 1, ..., k?

The following example of the 3P problem is called a positive instance: A = {16,15,17,14,14,20}, N = 48 and k = 2. This is because that we can find two subsets A1 = {16,15,17} and A2 = {14,14,20} such that \(\sum_{x \in A_1} x = \sum_{y \in A_2} y = 48\).

On the other hand, the following example is called a negative instance: A = {16,16,17,13,14,20}, N = 48 and k = 2. In this case, we cannot partition A into two subsets A1 and A2 such that \(\sum_{x \in A_1} x = \sum_{y \in A_2} y = 48\).

Given an instance I of the 3P problem, we create an instance of the 2PBD problem by setting B = 2k and building two compatible binary strings s and t as follows:

\(s = \left( \prod_{1 \le i \le 3k} 0001^{a_i} \right) 000\) and \(t = 0^{(3(3k+1)-k)}(01^N)^k\)

For example, let A = {8,8,8,7,8,9}, N = 24 and k = 2 be an instance I of the 3P problem. We then transform I into the following instance of the 2PBD problem: s = 0001^80001^80001^80001^70001^80001^9000, t = 0^19(01^24)^2 and B = 4.

Clearly, this problem transformation can be done in polynomial time.

Lemma 2. I is a positive instance of the 3P problem if and only if d(s, t) <= 2k in the 2PBD problem transformed from the 3P problem.

Proof. (=>) Suppose that I is a positive instance of the 3P problem. Then our task is to show that d(s, t) <= 2k. For convenience, we use 0-block to denote a maximal substring of 0's in a given string and 1-block to denote a maximal substring of 1's. For example, the string 10100110011 has four 1-blocks and three 0-blocks. The result that s can be transformed into t using at most 2k PBIs follows directly from the correctness of the following claim.

Claim 1. For 1 <= h <= k, s can be transformed into a string \(\psi_h = a_i \omega_h\), after performing h phases, each consisting of two PBIs, where \(\psi_h\) has the following specific properties:

- (a) The suffix (i.e., \(\omega_h\)) is equal to (01^N)^k and contains all 3h 1-blocks corresponding to the elements in U_h = A_j.

- (b) The prefix (i.e., a_i) contains the remaining 3(k - h) 1-blocks, each of them flanked by 0-blocks of length at least 3, except possibly a 0-block of length 2 at its right end.

The correctness of Claim 1 can be proved by induction on h. (Basis step) Let h = 1. Recall that I is a positive instance of the 3P problem. It means that we can partition a set A into k disjoint triplet subsets A1, A2, ..., Ak such that \(\sum_{a_i \in A_j} a_i = N\) for 1 <= h <= k. Let A_j = {a_x, a_y, a_z}. Note that a_x + a_y + a_z = N. Now, we re-write s as s_1 0001^{a_x} s_2 0001^{a_y} s_3 0001^{a_z} s_4 000, where s_1, s_2, s_3, s_4 and s_5 are substrings of s. Next, we use the following two PBIs to transform s into \(\psi_1\) by bringing three 1-blocks 1^{a_x}, 1^{a_y} and 1^{a_z} together. The string s_1 0001^{a_x} s_2 0001^{a_y} s_3 0001^{a_z} s_4 000 is transformed by the first PBI (that interchanges the two underlined substrings) into 1^{a_y} s_2 000 s_2 000 s_1 0001^{a_x} s_2 000, which is then transformed by second PBI to s_4 000 s_3 000 s_2 000 s_1 0001^{a_x} s_2 0001^{a_y}.

(Hypothesis step) We assume that Claim 1 holds for h - 1, where 1 <= h - 1 < k. In other words, we can use 2(h - 1) PBIs to transform s into the following string \(\psi_{h-1}\): s_1 001^{a_x} s_2 0001^{a_y} s_3 0001^{a_z} s_4 00(01^N)^{h-1}, where s_1, s_2, s_3 and s_4 are substrings of s and alpha_x + alpha_y = N. (Induction step) In this case, we still can use two PBIs to transform the above string into \(\psi_h\) as follows. The first PBI transforms s_1 0001^{a_x} s_2 0001^{a_y} s_3 0001^{a_z} s_4 00(01^N)^{h-1} into 1^{a_y} s_2 000 s_2 000 s_1 0001^{a_x} s_2 000 (01^N)^{h-1}, which can be further transformed by the second PBI into s_4 000 s_3 000 s_2 000 s_1 0001^{a_x} s_2 0001^{a_y} (01^N)^{h-1} = s_4 000 s_3 000 s_2 000 s_1 0001^{a_x} s_2 0001^{a_y}.

The discussion above shows the correctness of Claim 1. Based on Claim 1, we can use 2k PBIs to transform s into t, implying that d(s, t) <= 2k. Hence, we have shown that if I is a positive instance of the 3P problem, then d(s, t) <= 2k.

(<=) Suppose that I is a negative instance of the 3P problem. Then we want to show that d(s, t) > 2k. Note that in any sequence of PBIs that can transform s to t, there exists a PBI that must split a 1-block.

Basically, the result of a PBI acting on a string s is equivalent to that obtained by cutting s into four substrings and merging them together into new one, as illustrated in Figure 1. Hence, there are at most four merging points, denoted by \(\alpha\), \(\beta\), \(\gamma\) and \(\delta\) as shown in Figure 1, for a PBI.

![](img/207b1156b3e1975e9436d1783250becc_1999_0.png)

Figure 1: A prefix block-interchange acting on a string that involves four substrings s_1, s_2, s_3 and s_4, where s_2 and s_4 can be empty substrings.

Any sequence of PBIs transforming s into t must complete a list of following tasks at the merging points \(\alpha\), \(\beta\), \(\gamma\) and \(\delta\):

- (1) Merge two substrings B_1 and B_2 at least 2k + 1 times, where B_1 ends with "1" and B_2 starts with "1".
- (2) Merge two substrings B_1 and B_2, where B_1 ends with "1" and B_2 is an empty block.
- (3) Merge two substrings B_1 and B_2 at least k - 1 times, where either B_1 ends with "10" and B_2 starts with "1" or B_1 ends with "1" and B_2 starts with "01".
- (4) Merge two substrings B_1 and B_2 at least 3k times, where B_1 ends with "0" and B_2 starts with "0".

In the following, we show the reasons why these tasks must be completed at the merging points for transforming s into t.

Note that s has 3k 1-blocks, while t has k 1-blocks. Hence, transforming s into t must eliminate 2k 1-blocks and each elimination can only be done by merging two 1-blocks. Moreover, as mentioned before, there exists one PBI that must split a 1-block in s. Therefore, to transform s into t, we need to merge two substrings B_1 and B_2 at least 2k + 1 times, where B_1 ends with "1" and B_2 starts with "1".

Notice that the last character of string t is 1, but the last character of string s is not. Obviously, during the transformation, we need to use a PBI to bring at least one "1" to the end of the string. This is equivalent to merge two substrings B_1 and B_2, where B_1 ends with "1" and B_2 is an empty block.

Note that s has no singleton 0-block, but t has k - 1 singleton 0-blocks. Hence, to transform s into t, we need to merge two substrings B_1 and B_2 at least k - 1 times, where either B_1 ends with "10" and B_2 starts with "1" or B_1 ends with "1" and B_2 starts with "01".

Note that s has 3k + 1 0-blocks and t has k 0-blocks, where the 0-blocks in s are non-singleton. Hence, we need to decrease 2k + 1 0-blocks during the transformation from s to t. However, completing task (3) will produce additional k - 1 singleton 0-blocks, each of which comes from a non-singleton 0-block. Therefore, to transform s into t, we need to merge two substrings B_1 and B_2 at least (2k + 1) + k - 1 = 3k times, where B_1 ends with "0" and B_2 starts with "0".

It can be observed that no task described above can be completed at the merging point \(\alpha\), since for two substrings B_1 and B_2 to be merged at \(\alpha\), B_1 must be empty, while B_1 is not empty in any task mentioned above. Moreover, for each of the merging points \(\beta\), \(\gamma\) and \(\delta\), no two different tasks can be completed at the same time. In other words, a PBI can complete at most three tasks. As discussed above, there are 6k + 1 tasks to be completed. Therefore, we need to use at least \(\frac{6k+1}{3}\) PBIs to transform s into t. As a result, we have d(s, t) > 2k. Q.E.D.

## Theorem 3. The 2PBD problem is NP-complete.

Proof. Clearly, the 2PBD problem is in NP, since a positive answer that consists of at most B PBIs can be verified in polynomial time. According to Lemma 2, the 2PBD problem is NP-hard. Therefore, the 2PBD problem is NP-complete. Q.E.D.

By Theorem 3, the prefix block-interchange distance problem is NP-hard.

## 5 Conclusions

In this study, we first proposed a linear-time algorithm for solving the problem of sorting by prefix block-interchanges on binary strings. Next, we proved that the prefix block-interchange distance problem on binary strings is NP-hard. It will be an interesting future work to design an efficient algorithm to solve the problem of sorting by
