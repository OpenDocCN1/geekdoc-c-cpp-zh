We now make the connection between orthogonal matrices and orthogonal linear operators on \(\mathbb{R}^n\) (this can in fact be generalized to any Euclidean space).

# **Theorem 5.4** Consider the Euclidean space \(\mathbb{R}^n\) with the standard dot product. For any \(A \in M_{nn}\) define \(T \in L(\mathbb{R}^n)\) by \(T(v) = Av\). Then \(A\) is orthogonal iff \(T\) is orthogonal.

# **Proof 5.7** First observe that for any matrix \(A\) and \(v, w \in \mathbb{R}^n\),

\(Av \cdot Aw = (Aw)^T Av = (A^T Aw)^T v = (A^T Aw) \cdot v = v \cdot (A^T Aw)\).

Assuming that \(A\) is orthogonal, using the above observation notice that

\(T(v) \cdot T(w) = Av \cdot Aw = v \cdot (A^T Aw) = v \cdot w\).

Hence, \(T\) is orthogonal. Now assume that \(T\) is orthogonal, i.e. \(v \cdot w = Av \cdot Aw\) for all \(v, w \in \mathbb{R}^n\). Then by the first observation, for all \(v, w \in \mathbb{R}^n\), \(v \cdot w = Av \cdot Aw = v \cdot A^T Aw\) or equivalently \(v \cdot (w - A^T Aw) = 0\) or \((I - A^T A)w = 0\). Now, by Exercise 9 in Section 5.1, this implies that \((I - A^T A)w = 0\). Since this last statement is true for all \(w \in \mathbb{R}^n\), by Exercise 7 in Section 1.5, \(I - A^T A = 0\) and so \(A^T A = I\).

# **Corollary 5.1** A linear operator \(T \in L(\mathbb{R}^n)\) is orthogonal iff \([T]_{ST}\) is orthogonal.

# **Proof 5.8** This follows immediately from the fact that \(T(v) = [T]_{ST} v\).

# **5.3.2 Application: Rotations and Reflections**

We are ready to prove a classification theorem. We will classify \(2 \times 2\) real orthogonal mappings and matrices. Let \(T \in L(\mathbb{R}^2)\) be orthogonal. Set \(T(\hat{i}) = [a, b]\) and \(T(\hat{j}) = [c, d]\). Then, using the fact that \(T\) is also an isometry,

\(1 = |\hat{i}| = |T(\hat{i})| = |[a, b]| = a^2 + b^2\).

Similarly, \(c^2 + d^2 = 1\). Since \(\hat{i} \perp \hat{j}\) and \(T\) is orthogonal, it follows that \(T(\hat{i}) \perp T(\hat{j})\) and so \(ac + bd = 0\). Then

\(0 = (ac + bd)^2 = a^2 c^2 + 2abcd + b^2 d^2 = a^2 c^2 + 2ac(-ac) + (1 - a^2)(1 - c^2) = 1 - a^2 - c^2\).

Hence, \(a^2 + c^2 = 1\). In a similar manner one can deduce that \(b^2 + d^2 = 1\). But then \(d^2 = 1 - c^2 = a^2\) and so \(d = \pm a\). Similarly, one can show that \(c = \pm b\).

Assume first that we are in the case that \(d = a\). Then \(a(c + b) = 0\), so either \(a = 0\) (in which case \(d = 0\) and so \(c = \pm 1\)) or \(c = -b\).

In the case that \(d = -a\). Then \(a(c - b) = 0\), so either \(a = 0\) (in which case \(d = 0\) and so \(c = \pm 1\)) or \(c = b\).