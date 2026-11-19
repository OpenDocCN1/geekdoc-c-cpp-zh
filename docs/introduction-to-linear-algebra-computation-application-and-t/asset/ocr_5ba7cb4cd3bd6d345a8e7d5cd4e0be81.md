# EXERCISES

+   1. For each of the following vector spaces $V$ with subspace $U$, find a basis for $V/U$.
+   
+   a. $V = \mathbb{R}^4$ and $U = \{ [a, -a, -b, b] : a, b \in \mathbb{R} \}$.
+   
+   b. $V = P_3$ and $U = \{ a + bx + (a+b)x^2 - bx^3 : a, b \in \mathbb{R} \}$.
+   
+   c. $V = M_{22}$ and $U = D_{22}$.

+   2. Given positive integers $m$ and $n$ with $m < n$, determine what the quotient space $\mathbb{R}^n / \mathbb{R}^m$ is isomorphic to.

+   3. Verify the Basic Properties listed in Lemma 4.12.

+   4. Verify that $V/U$ together with the well-defined operations for coset addition and scalar multiplication satisfies the axioms of a vector space.

+   5. Verify that scalar multiplication as defined for $V/U$ is well-defined as stated in Lemma 4.13.

+   6. Verify that $\nu : V \to V/U$ by $\nu(v) = v + U$ is a linear transformation which maps onto $V/U$.

+   7. Prove for any vector space $V$ that $V/\{0\} \simeq V$ and $V/V \simeq \{0\}$, the trivial vector space.

+   8. Prove that if $u_1, ..., u_k$ is a basis for a subspace $U$ of a finite dimensional vector space $V$ and we extend this basis to a basis for $V$, say $u_1, ..., u_k, v_{k+1}, ..., v_n$, then $v_{k+1} + U, ..., v_n + U$ forms a basis for $V/U$.

+   9. Prove that the map $S$ defined in Theorem 4.16 is a linear transformation.

# 4.9 DUAL VECTOR SPACE

To every vector space we can associate a dual vector space which is a useful structure to have around in order to prove some important results in linear algebra.

# Definition 4.22 Let $V$ be a vector space.

+   1. The dual space of $V$, written $V^* = L(V, \mathbb{R})$, i.e. linear transformations from $V$ to the real numbers.

+   2. An element $\phi \in V^*$ is called a linear functional.

# Example 4.46 We list here several important linear functionals.

+   1. The trace of a matrix is a linear functional in $M_{nn}^*$, since $tr(A+B) = tr(A) + tr(B)$ for any square matrices $A, B$ and $tr(aA) = a tr(A)$ for any scalar $a \in \mathbb{R}$ and square matrix $A$.