# **Theorem 3.11** For an \(n \times n\) square matrix \(A\) the following are equivalent:

+   i. \(A\) is invertible.
+   
+   ii. \(A\) is equivalent to \(I\).
+   
+   iii. The linear system \(AX = B\) has a unique solution for any \(B \in \mathbb{R}^n\).
+   
+   iv. \(A\) is a product of elementary matrices.
+   
+   v. The linear system \(AX = 0\) has only the trivial solution.
+   
+   vi. \(rk(A) = n\).
+   
+   vii. \(|A| \neq 0\).
+   
+   viii. The columns (or rows) of \(A\) are linearly independent in \(\mathbb{R}^n\).
+   
+   ix. The columns (or rows) of \(A\) span \(\mathbb{R}^n\).
+   
+   x. The columns (or rows) of \(A\) form a basis for \(\mathbb{R}^n\).

The last topic in this section is the notion of coordinates. The definition of coordinates relies on the result of Theorem 3.9.

# **Definition 3.15** Let \(v_1, ..., v_n\) be a basis for a vector space \(V\). Then \((v_1, ..., v_n)\) is called an ordered basis.

Ordered bases function as ordered tuples do. For instance, the following ordered bases are not equal: \((v_1, v_2) \neq (v_2, v_1)\) even though the sets, \(\{v_1, v_2\}\) and \(\{v_2, v_1\}\) are equal. In other words the order in which basis vectors are listed has become important. It will be useful as well to adopt the notation \(B = (v_1, ..., v_n)\).

# **Definition 3.16** Let \(B = (v_1, ..., v_n)\) be an ordered basis for a vector space \(V\) and take \(v \in V\). By Theorem 3.9, there exist unique scalars \(a_1, ..., a_n\) such that \(v = a_1v_1 + ... + a_nv_n\). These scalars \(a_1, ..., a_n\) are called the coordinates of \(v\) with respect to the basis \(B\).

We normally represent these coordinates as an \(n\)-tuple in \(\mathbb{R}^n\), i.e as \([a_1, ..., a_n]\). We also adopt the notation \([v]_B = [a_1, ..., a_n]\) for the coordinates of \(v\) with respect to the ordered basis \(B\).

Note that the coordinates of a vector \(v\) will change when the ordered basis \(B\) changes (even if simply the order of the basis vectors should change). In other words, the coordinates we find for \(v\) are completely dependent upon the ordered basis in question.

# **Example 3.52** Consider the following ordered basis for \(\mathbb{R}^3\).