+   iii) every other eigenvalue \(\lambda\) of \(A\) satisfies \(|\lambda| < \rho\);

+   iv) there exists an eigenvector \(\phi\) of \(A^T\) associated with the eigenvalue \(\rho\) and whose components are strictly positive.

COROLLARY 1.6.– Let \(A \in M_n(\mathbb{R})\) be a matrix with non-negative coefficients \(a_{k,j}\). Its spectral radius \(\rho(A)\) is an eigenvalue and there exists an eigenvector for that eigenvalue whose coordinates are non-negative.

The statement in theorem 1.13 (which we will prove further below) does not apply to the Leslie matrix \(L\), since that matrix's coefficients are not all positive. However, we will be able to use the following variant.

COROLLARY 1.7.– Let \(B \in M_n(\mathbb{R})\). We assume there exists a \(q \in \mathbb{N}\), such that the coefficients of \(B^q\) are strictly positive\(^9\). Then, the conclusions of the Perron–Frobenius theorem apply to the matrix \(B\).

This corollary applies to the Leslie matrix since the fertility rates \(f_j\) and the transition rates \(t_{j+1,j}\) are all strictly positive. This assumption excludes, in particular, the case of populations whose older age group \(j \in \{1, \dots, j_0\}\) is infertile, as well as those whose older age groups \(j \in \{j_1, \dots, n\}\) have become sterile. To justify the fact that the Leslie matrix \(L\) satisfies the assumptions of corollary 1.7, we provide an induction argument. Let \(k \in \{1, \dots, n-1\}\). We assume that \(L^k\) is such that \((L^k)_{m,i} > 0\) for every \(m \in \{1, \dots, k\}\), \(i \in \{1, \dots, n\}\) and \((L^k)_{k+1,1} > 0\), \((L^k)_{k+2,2} > 0 \dots (L^k)_{k+(n-k),n-k} > 0\). This property is satisfied by \(k=1\). We use the relation

```
\((L^{k+1})_{i,j} = \sum_{\ell=1}^n (L^k)_{i,\ell} L_{\ell,j},\)
```

knowing that those matrices' coefficients are positive or zero. On the one hand, we have

```
\((L^{k+1})_{m,j} \ge (L^k)_{m,1} f_j > 0\)
```

for all \(m \in \{1, \dots, k\}\) and \(j \in \{1, \dots, n\}\) (the rows of strictly positive coefficients remain strictly positive) and

```
\((L^{k+1})_{k+1,j} \ge (L^k)_{k+1,1} f_j > 0\)
```