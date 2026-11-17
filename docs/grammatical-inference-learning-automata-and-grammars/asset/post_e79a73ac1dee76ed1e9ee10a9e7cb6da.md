
### 3.5.4 The all k-subsequences kernel

The all k-subsequences kernel computes the dot product of two vectors of which each component is the number of occurrences of contiguous or non-contiguous subsequences of length at most k in a string.

We consider all subsequences of length at most k. The goal of this kernel is to grow with the number of shared subsequences of bounded length. Alternatively, one counts all the alignments of at most k symbols between the two strings.

**Definition 3.5.4 (All k-subsequences kernel)** The feature space associated with the embedding of the all k-subsequences kernel is indexed by \( I = \Sigma^{\le k} \), with the component labelled by \( u \) given by

\(\phi_u^{U,k}(x) = |\{i : x = u(i)\}|, u \in I,\)

that is, the count of the number of times the indexing string \( u \) occurs as a subsequence in the string \( x \). The associated kernel is defined by:

\( k^{U,k}(x, y) = \langle \phi^{U,k}(x), \phi^{U,k}(y) \rangle = \sum_{u \in \Sigma^{\le k}} \phi_u^{U,k}(x) \phi_u^{U,k}(y). \)

We will also write: \(\forall x \in \Sigma^*, \phi_\lambda^{U,k}(x) = 1.\)

**Example 3.5.2** All the 2-subsequences in the strings bac, baa, cab and bad are given in the following table:

| \(\phi^{U,2}\) | \(\lambda\) | a | b | c | d | aa | ab | ac | ad | ba | bc | bd | ca | cb |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bac | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 |
| baa | 1 | 2 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 |
| cab | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| bad | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 |

with all other dimensions indexed by other strings of length 2 having value zero. So the all 2-subsequences kernel between baa and bad has value

\(\kappa^{U,2}(\text{baa}, \text{bad}) = 6.\)

### 3.5.5 The all-subsequences kernel

We now extend the previous kernel to the case where we do not bound a priori the size of the subsequences. The all-subsequences kernel associates to each string a vector where each component is the number of occurrences of contiguous or non-contiguous subsequences in a string.

This also corresponds to counting the number of alignments between two strings.

**Definition 3.5.5 (All-subsequences kernel)**

The feature space associated with the embedding of the all-subsequences kernel is indexed by \( I = \Sigma^* \), with the component labelled by \( u \) given by

\(\phi_u^U(x) = |\{ \mathbf{i} : u = x(\mathbf{i}) \}|, u \in I,\)

that is, the count of the number of times the indexing string \( u \) occurs as a subsequence in the string \( x \). The associated kernel is defined by:

\(\kappa^U(x, y) = \langle \phi^U(x), \phi^U(y) \rangle = \sum_{u \in \Sigma^*} \phi_u^U(x) \phi_u^U(y).\)

Note that the number of empty alignments is 1, so \(\forall x \in \Sigma^*, \phi_\Lambda^U(x) = 1\).

**Example 3.5.3**

All the subsequences in the strings bac, baa, cab are given in the following table:

| \(\phi^U\) | \(\lambda\) | a | b | c | aa | ab | ac | ba | bc | ca | cb | bac | baa | cab |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bac | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 |
| baa | 1 | 2 | 1 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| cab | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 |

with all other dimensions indexed by the (infinitely many!) other strings of \(\Sigma^*\) having value zero.

So the all-subsequences kernel values for the pairs baa and bac, and aaba and abac, are

\(\kappa^U(baa, bac) = 1+3+2=6\)

\(\kappa^U(aaba, abac) = 1+7+6+2 = 16.\)

### 3.5.6 The gap-weighted subsequences kernel

The idea of the gap-weighted subsequences kernel is to associate to each string a vector where each component is a weight which measures the degree of contiguity of the subsequence of length \( k \) (\( k \) fixed) in the string. The goal is to penalise those alignments that use letters far apart.

**Definition 3.5.6 (Gap-weighted subsequences kernel)**

We consider all contiguous and non-contiguous subsequences of length \( k \) where the gaps are weighted by \( \gamma \). The feature space associated with the gap-weighted subsequences kernel of length \( k \) is indexed by \( I = \Sigma^k \), with the embedding given by

\(\phi_u^G(x) = \sum_{\mathbf{i}: u=x(\mathbf{i})} \gamma^{l(\mathbf{i})}, u \in \Sigma^k.\)

The associated kernel is defined as

\(\kappa^{G,k}(x, y) = \langle \phi^G(x), \phi^G(y) \rangle = \sum_{u \in \Sigma^k} \phi_u^G(x) \phi_u^G(y).\)

**Example 3.5.4** Consider the simple strings bac, baa, cab and bad. Fixing k = 2, the strings are mapped as follows:

| \(\phi^{G,2}\) | aa | ab | ac | ad | ba | bc | bd | ca | cb |
|---|---|---|---|---|---|---|---|---|---|
| bac | 0 | 0 | \(\gamma^2\) | 0 | \(\gamma^2\) | \(\gamma^3\) | 0 | 0 | 0 |
| baa | \(\gamma^2\) | 0 | 0 | 0 | \(\gamma^2 + \gamma^3\) | 0 | 0 | 0 | 0 |
| cab | 0 | \(\gamma^2\) | 0 | 0 | 0 | 0 | 0 | \(\gamma^2\) | \(\gamma^3\) |
| bad | 0 | 0 | 0 | \(\gamma^2\) | \(\gamma^2\) | 0 | \(\gamma^3\) | 0 | 0 |

with all other coordinates having value zero.

So the gap-weighted subsequences kernel between baa and bad has value

\(\kappa^{G,2}(baa, bad) = \gamma^4 + \gamma^5.\)

If practically the idea is that the value of \(\gamma\) is less than 1, for theoretical reasons an interesting value for \(\gamma\) is 2. Complexity of the computation of this kernel is \(O(k \cdot |x| \cdot |y|)\).

### 3.5.7 How do we compute a kernel?

The goal in most cases is obviously to avoid computing all the \(\phi_u(x)\) and then using the dot product. This requires computing the kernel directly. Dynamic programming is typically used for this. Algorithms for the different kernels presented in this section can be found in the literature. Just to give the spirit, we present in Algorithm 3.2 the computation of the all-subsequences kernel.

Note that \(\kappa(a_1 \cdots a_m, b_1 \cdots b_n)\) counts the number of good alignments between \(x = a_1 \cdots a_m\) and \(y = b_1 \cdots b_n\). And this count can be decomposed into on one hand those alignments where \(a_m\) is not used (this is then \(\kappa(a_1 \cdots a_{m-1}, b_1 \cdots b_n)\)) and on the other those alignments where \(a_m\) is used: in this case \(a_m\) is aligned with one of \(b_1 \cdots b_n\) (for example \(b_j\) with \(b_j = a_m\)). We count this in an auxiliary variable, denoted by Aux[j].

```
Algorithm 3.2: Computing the all-subsequences kernel.

Input: \(a_1 \cdots a_m, b_1 \cdots b_n\)
Output: \(K[m][n] = \kappa(a_1 \cdots a_m, b_1 \cdots b_n)\)
for \(j \in [n]\) do
    \(K[0][j] \leftarrow 1\)    /* Only the empty alignment */
end
for \(i \in [m]\) do
    \(last \leftarrow 0\);
    \(Aux[0] \leftarrow 0\);
    for \(j \in [n]\) do    /* \(a_1 \cdots a_i, b_1 \cdots b_j\) */
        \(Aux[j] \leftarrow Aux[last]\)
    end
    if \(a_i = b_j\) then \(Aux[j] \leftarrow Aux[last] + K[i-1][j-1]\);
    \(last \leftarrow j\);
    for \(j \in [n]\) do \(K[i][j] \leftarrow K[i-1][j] + Aux[j]\)
end
return \(K[m][n]\)
```

## 3.6 Some simple classes of languages

Languages are sets of strings and can be defined in many ways. In the next chapter we will use grammars and automata to generate or recognise strings, but it is possible to define simple classes of languages through topological operations.

\(\mathcal{FIN}(\Sigma)\) is the class of all finite languages over an alphabet \(\Sigma\).

### 3.6.1 Balls

Let \(u\) be a string over an alphabet \(\Sigma\). \(B_r(u) = \{x \in \Sigma^* : d_{edit}(u, x) \le r\}\) is a **ball of strings**. \(r \in \mathbb{N}\) is the **radius** of the ball, and \(u\) is the **centre** of the ball.

We denote by \(\text{BALL}(\Sigma)\) the class of all balls over an alphabet \(\Sigma\). Those balls that have the radius at most as long as the length of the centre are called **good balls**. The class of all good balls over an alphabet \(\Sigma\) is denoted by \(\text{GB}(\Sigma)\).

### 3.6.2 Cones

Let \(u\) be a string over an alphabet \(\Sigma\). \(K(u) = \{x \in \Sigma^* : x \sqsubseteq_{subseq} u\}\) is a **cone**.

We denote by \(\text{CONE}(\Sigma)\) the class of all cones over an alphabet \(\Sigma\).

### 3.6.3 Co-cones

Let \(u\) be a string over an alphabet \(\Sigma\). \(K(u) = \{x \in \Sigma^* : u \sqsubseteq_{subseq} x\}\) is a **cocone**.

We denote by \(\text{COCONES}(\Sigma)\) the class of all cocones over an alphabet \(\Sigma\).

## 3.7 Exercises

- 3.1 Prove that if \(L\) is a finite set, then so is \(\text{PREF}(L)\).
- 3.2 Compute \(u^{-1}L\) and \(Lu^{-1}\) for:
