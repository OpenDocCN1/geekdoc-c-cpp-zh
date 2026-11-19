We can now present the algorithm for the QR factorization. Recall that \(A\) is an \(n \times n\) invertible matrix with columns \(v_1, v_2, \dots, v_n\). Define \(Q\) to be the matrix whose columns are \(u_1, u_2, \dots, u_n\). By Theorem 5.2 iv, \(Q\) is an orthogonal matrix. Now define another matrix \(R = [r_{ij}]\) as follows. For \(1 \le i, j \le n\),

```
\(r_{ij} = \begin{cases} u_i \cdot v_j & i < j \\ |u_i|, & i = j \\ 0, & i > j \end{cases}\)
```

By its very definition, \(R\) is upper triangular, but furthermore \(A = QR\) which is the QR factorization. We now verify that \(A = QR\).

# **Theorem 5.5** Consider \(A, Q\) and \(R\) as defined above. Then \(A = QR\).

**Proof 5.10** Let \(R = [c_1 \ c_2 \ \cdots \ c_n]\) represented in columns. By Lemma 1.1, \(QR = [Qc_1 \ Qc_2 \ \cdots \ Qc_n]\) represented in columns. By Lemmas 1.2 and 5.6.2,

```
\(Qc_1 = \sum_{i=1}^n r_{i1} u_i = r_{11} u_1 = |w_1| u_1 = v_1.\)
```

For \(1 < j \le n\), by Lemmas 1.2 and 5.6.3,

```
\(Qc_j = \sum_{i=1}^n r_{ij} u_i = \sum_{i=1}^j r_{ij} u_i = \sum_{i=1}^{j-1} r_{ij} u_i + r_{jj} u_j = \sum_{i=1}^{j-1} (u_i \cdot v_j) u_i + |w_j| u_j = v_j.\)
```

This proves that \(QR = [v_1 \ v_2 \ \cdots \ v_n] = A\).

# **Example 5.16** We will perform the QR factorization algorithm on Example 5.15 where

```
\(A = \begin{bmatrix} 1 & 1 & -1 \\ 1 & -1 & 1 \\ 1 & 1 & 1 \end{bmatrix}.\)
```

According to the notation used in this section,

```
\(v_1 = [1, 1, 1], v_2 = [1, -1, 1], v_3 = [-1, 1, 1].\)
```

Now we use the Gram-Schmidt process to generate an orthogonal basis. One can show that this basis is

```
\(w_1 = [1, 1, 1], w_2 = [2/3, -4/3, 2/3], w_3 = [-1, 0, 1].\)
```

We then normalize \(w_1, w_2, w_3\) to obtain