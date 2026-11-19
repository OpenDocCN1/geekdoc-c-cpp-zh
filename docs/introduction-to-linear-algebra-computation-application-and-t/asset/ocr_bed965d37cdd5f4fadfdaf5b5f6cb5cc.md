+   2. Prove the following facts about conjugate transpose for $A, B \in M_{mn}(\mathbb{C})$ and $a \in \mathbb{C}$:
+   
+   a. $(A^*)^* = A.$
+   b. $(A + B)^* = A^* + B^*.$
+   c. $(aA)^* = \bar{a}A^*.$
+   d. $(AB)^* = B^*A^*.$
+   e. $|A^*| = |\overline{A}|.$

+   3. Prove that the set of all Hermitian matrices are a subspace of $M_{nn}(\mathbb{C})$.

+   4. Prove that the set of all Skew-Hermitian matrices are a subspace of $M_{nn}(\mathbb{C})$.

+   5. What can we say about the diagonal entries of a Skew-Hermitian matrix? Prove your statement.

+   6. Prove that if $P$ and $Q$ are unitary matrices, then so is $PQ$.

+   7. Prove that a unitary matrix has determinant equal to $\pm 1$.

+   8. Prove that the following are complex inner product spaces:
+   
+   a. Consider the complex vector space $\mathbb{C}^n$. For $v, w \in \mathbb{C}^n$, define the complex inner product $\langle v|w \rangle = \bar{v}^T w.$
+   b. Consider the complex vector space $M_{mn}(\mathbb{C})$. For $A, B \in M_{mn}(\mathbb{C})$, define the complex inner product $\langle A|B \rangle = tr(B^*A).$

+   9. Prove the following consequences for a complex inner product space:
+   
+   a. $\langle w|u+v \rangle = \langle w|u \rangle + \langle w|v \rangle$, for all $u, v, w \in V.$
+   b. $\langle v|aw \rangle = \bar{a}\langle v|w \rangle$, for all $v, w \in V$ and $a \in \mathbb{C}.$

+   10. Verify that the Gram-Schmidt Process continues to function for a complex inner product space.

# 5.6 ORTHOGONAL PROJECTIONS AND BEST APPROXIMATION

In this section, our ultimate goal is to define what it means to be a *best approximation* and how to find it. This approximation will then be applied in Section 5.9. Recall the following definitions for the inner product space $\mathbb{R}^n$ from Section 1.2:

$\text{comp}_v u = \frac{u \cdot v}{|u|}$

$\text{proj}_v u = \frac{u \cdot v}{u \cdot u} u.$

We now formally extend these definitions to arbitrary inner product spaces. Although we will lose the geometric interpretation of these definitions in this general