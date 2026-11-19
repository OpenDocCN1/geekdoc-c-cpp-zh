The final application is a new result not reproved which employs quotient spaces.

# **Theorem 4.16** Every square matrix is triangularizable over the complex numbers, i.e. given a matrix \(A \in M_{nn}(\mathbb{C})\) there exists an invertible matrix \(P \in M_{nn}(\mathbb{C})\) and a upper triangular matrix \(B \in M_{nn}(\mathbb{C})\) such that \(P^{-1}AP = B\).

# **Proof 4.27** Let \(T\) be the familiar linear operator on \(\mathbb{C}^n\) defined by \(T(v) = Av\). We will show that \(T\) (and therefore \(A\)) is triangularizable. The bulk of the proof relies on the following claim:

# **Claim:** For any linear operator \(T \in L(\mathbb{C}^n)\), there exists a ordered basis \(B = (v_1, ..., v_n)\) for \(\mathbb{C}^n\) such that \(T(v_i) \in \text{span}(v_1, ..., v_i)\) for \(i = 1, 2, ..., n\) (such a basis is called a **fan basis**).

We prove the Claim by induction on n. For n = 1, \(T \in L(\mathbb{C})\) and \(\mathbb{C} = \text{span}(v_1)\) so evidently, \(T(v_1) \in \text{span}(v_1)\). For n > 1, first set \(A = [T]_{ST}\) and consider the characteristic polynomial \(p_A(t)\). Since every polynomial has a root in \(\mathbb{C}\), set \(\lambda_1\) to be a root of \(p_A(t)\), an eigenvalue of \(T\) with respect to some eigenvector \(v_1\). Set \(U = \text{span}(v_1)\). Certainly, \(T(U) \subseteq U\). Indeed, for any \(av_1 \in U\), we have

\(T(av_1) = aT(v_1) = a\lambda_1 v_1 \in \text{span}(v_1) = U\).

Now consider the map \(S : V/U \to V/U\) by \(S(v+U) = T(v)+U\). Since the domain of \(S\) is a quotient space, we need to check that it is well-defined. To that end, suppose that \(v+U = w+U\), then \(v-w \in U\), but then \(T(v-w) \in U\) (see above) which means that \(T(v) - T(w) \in U\), and so \(T(v) + U = T(w) + U\), i.e. \(S(v) = S(w)\). We leave it as an exercise to show that \(S\) is a linear transformation.

Now \(\text{dim}(V/U) = \text{dim}(V) - \text{dim}(U) = n - 1\), so by induction \(S\) has a fan basis, i.e. there is a basis for \(V/U\), say \(v_2 + U, ..., v_n + U\), such that

\(S(v_i + U) \in \text{span}(v_2 + U, ..., v_i + U) \text{ for } i = 2, ..., n.\)

Equivalently, for \(i = 2, ..., n\) and some scalars \(a_2, ..., a_i \in \mathbb{C}\),

\(S(v_i + U) = a_2(v_2 + U) + \cdots + a_i(v_i + U) = (a_2v_2 + \cdots + a_iv_i) + U.\)

Therefore, by definition of \(S\), \(T(v_i) + U = (a_2v_2 + \cdots + a_iv_i) + U\) and so \(T(v_i) - (a_2v_2 + \cdots + a_iv_i) \in U\) which means \(T(v_i) - (a_2v_2 + \cdots + a_iv_i) = a_1v_1\) for some \(a_1 \in \mathbb{C}\) and so

\(T(v_i) = a_1v_1 + \cdots + a_iv_i \in \text{span}(v_1, ..., v_i).\)

Hence, the Claim is proved. Having shown this Claim, it's easy to see that \([T]_B\) is upper triangular. Furthermore, \([T]_{ST} = A\). Therefore, by similarity of matrices the theorem is proved.