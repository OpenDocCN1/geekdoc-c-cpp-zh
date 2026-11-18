$(S_1, S_2, ..., S_r)$ be the sequence of induced substrings. The cost of $(\ell_1, \ell_2, ..., \ell_r)$ is defined as the number of substrings in $(S_1, S_2, ..., S_r)$ that are not palindromes.

**Definition 3.** Given any two strings p and q of the same length, the inverted decomposition distance of p and q, denoted by $\delta(p, q)$, is defined as the minimum cost among all possible inverted decompositions of p and q if $p \bowtie q$; otherwise, the inverted decomposition distance of p and q is infinite.

For example, if p = gcagctgt and q = gcacgtgt, then there are only three inverted decompositions (2, 1, 2, 1, 1), (2, 1, 2, 3) and (5, 3) between p and q. Moreover, the sequences of the induced substrings are (cg, a, cg, t, g, t), (cg, a, cg, tgt) and (cgacg, tgt), respectively. By definition, the costs of these three inverted decompositions are 2, 2 and 1, respectively. Hence, the inverted decomposition distance of p and q is $\delta(p, q) = 1$.

Now, we define the approximate string matching problem under non-overlapping inversion distance as follows.

# **Approximate string matching problem under non-overlapping inversion distance as follows.**

**Input:** A text t of length n, a pattern p of length m and a non-negative integer k, where n >= m.
**Output:** All locations i of t, where 0 <= i <= n - 1, such that the inverted decomposition distance between t[i, i + m - 1] and p is less than or equal to k.

For example, given a text t = actatgtat, a pattern p = atgt and k = 1, the locations 3 and 5 of the text t are the output of the approximate string matching problem under non-overlapping inversion distance, since it can be verified $\delta(t[3, 6], p) = 0$ and $\delta(t[5, 8], p) = 1$. In other words, the purpose of this problem is to find all locations in the text t that match the pattern p with at most k non-overlapping inversions.

# 3 A Dynamic Programming Algorithm

In this section, we design a polynomial-time algorithm based on the dynamic programming approach to solve the approximate string matching problem under non-overlapping inversion distance. First of all, we introduce some definitions, as well as useful properties and lemmas, which were given in the study by Cantone et al. [3].

**Property 1 ([3]).** For two strings p and q and a character c, we have (p . c, q) = (s . c : s \in (p, q) and c . s^R \in Q) U {\epsilon}.

**Definition 4.** Let M(i, j) be the set of all integers r, where 0 <= r <= j, such that p[0, r) has an occurrence under non-overlapping inversions at location i of the text t for -m + 1 <= i <= n - m and 0 <= j < m, or more formally,

```
M(i, j) = \begin{cases} \{0 \le r \le j : t[i, i + r] \bowtie p[0, r]\} \cup \{-1\}, & \text{if } i \ge 0 \text{ and } j \ge 0 \\ \{-1\}, & \text{otherwise.} \end{cases}
```

Notice that t[i, i + j] \bowtie p[0, j] if and only if j \in M(i, j) and hence t[i, i + m - 1] \bowtie p if and only if m - 1 \in M(i, m - 1).