+   (b) ✓/✗ Suppose that BC = CB. Use part (a) to prove the following formula. Show that this implies formula (7.7) for n = 3.

$(B + C)^3 = B^3 + 3B^2C + 3BC^2 + C^3$

+   (c) Let notation be as in (7.8) on page 423. Prove that for $1 \le k \le n$

\(\binom{n+1}{k} = \binom{n}{k} + \binom{n}{k-1}\)

+   (d) Suppose that BC = CB. Assume that formula (7.7) on page 423 holds for some n. Use $(B + C)^{n+1} = B(B + C)^n + C(B + C)^n$ together with part (d) to prove

$(B + C)^{n+1} = \sum_{k=0}^{n+1} \binom{n+1}{k} B^k C^{n+1-k}$

Remark. It follows from Exercise 7.11(d) and mathematical induction that formula (7.7) on page 423 holds for all n. Specifically, 7.11(d) is formula (7.7) with n replaced by n + 1. Hence, 7.11(d) says that if (7.7) holds for some n, it also holds for n + 1. Since (7.7) holds for n = 1, 7.11(d) implies that it holds for n = 2. Since it holds for n = 2, 7.11(d) implies that it holds for n = 3, etc.

# 7.2 CHAIN BASES

Let A be an n x n matrix. We assume that its characteristic polynomial $P_A(x)$ factors as a product of powers of linear terms

$P_A(x) = \pm(x - \lambda_1)^{n_1}(x - \lambda_2)^{n_2} \cdots (x - \lambda_k)^{n_k}$ (7.11)

where $\lambda_i \in \mathbb{K}$. From the Fundamental Theorem of Algebra, the existence of such a factorization is automatic if $\mathbb{K} = \mathbb{C}$.

We commented (without proof) in Section 5.1 that the dimension of the $\lambda_i$ eigenspace of A is at most $n_i$. It could, however, be less. The following theorem explains this phenomenon as well as proves our comment.

Theorem 7.1 Let A be an n x n matrix whose characteristic polynomial p factors as in (7.11) with all of the $\lambda_i \in \mathbb{K}$. Then, for each i, $\dim(\mathbb{K}^n(A, \lambda_i)) = n_i$. Furthermore, if $X \in \mathbb{K}^n(A, \lambda_i)$, then $(A - \lambda_i I)^n X = 0$ - i.e., $\mathbb{K}^n(A, \lambda_i) = \mathbb{K}^n(A, \lambda_i, n)$.

If A is an upper triangular matrix, then its diagonal entries are its eigenvalues. Let $\lambda_1, \dots, \lambda_k$ be a listing of these eigenvalues. We say that A is in **standard form** relative to the given listing, if its eigenvalues occur on the diagonal of A in the stated order