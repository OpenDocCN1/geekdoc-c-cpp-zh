# Unit 3

# A Better Estimate for Distinct Elements

# 3.1 The Problem

We revisit the DISTINCT-ELEMENTS problem from Unit 2, giving a better solution, in terms of both approximation guarantee and space usage. We also seek good time complexity. Thus, we are again in the vanilla streaming model. We have a stream \(\sigma = (a_1, a_2, a_3, \dots, a_m)\), with each \(a_i \in [n]\), and this implicitly defines a frequency vector \(f = (f_1, \dots, f_n)\). Let \(d = |\{j : f_j > 0\}|\) be the number of distinct elements that appear in \(\sigma\). We want an \((\epsilon, \delta)\)-approximation (as in Definition 0.2.1) to \(d\).

# 3.2 The BJKST Algorithm

In this section we present the algorithm dubbed BJKST, after the names of the authors: Bar-Yossef, Jayram, Kumar, Sivakumar and Trevisan [BIK<sup>+</sup>02]. The original paper in which this algorithm is presented actually gives three algorithms, the third (and, in a sense, "best") of which we are presenting. The "zeros" notation below is the same as in Section 2.2. The values \(b\) and \(c\) are universal constants that will be determined later, based on the desired guarantees on the algorithm's estimate.

```
Algorithm 4 The BJKST algorithm for DISTINCT-ELEMENTS
Initialize:
1: Choose a random hash function \(h : [n] \rightarrow [n]\) from a 2-universal family
2: Choose a random hash function \(g : [n] \rightarrow [b\epsilon^{-4} \log^2 n]\) from a 2-universal family
3: \(z \leftarrow 0\)
4: \(B \leftarrow \varnothing\)
Process (token j):
5: If zeros(h(j)) \(\ge z\) then
6: \(B \leftarrow B \cup \{(g(j), zeros(h(j)))\}\)
7: While \(|B| \ge c/\epsilon^2\) do
8: \(z \leftarrow z + 1\)
9: shrink B by removing all \((\alpha, \beta)\) with \(\beta < z\)
Output: \(|B|2^z\)
```

Intuitively, this algorithm is a refined version of the tidemark algorithm from Section 2.2. This time, rather than simply tracking the maximum value of zeros(h(j)) in the stream, we try to determine the size of the bucket B consisting