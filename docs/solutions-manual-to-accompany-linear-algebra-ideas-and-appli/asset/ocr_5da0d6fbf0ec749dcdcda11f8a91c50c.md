# 6.149 Prove that the following matrices are unitary.

+   (a)
+   \[
+   \frac{1}{\sqrt{3}} \begin{bmatrix} 1 & 1-i \\ i+1 & -1 \end{bmatrix}
+   \]
+   
+   (b)
+   \[
+   \frac{1}{9} \begin{bmatrix} 5 & -4i & -6-2i \\ 4i & 5 & -2+6i \\ -6+2i & -2-6i & -1 \end{bmatrix}
+   \]
+   
+   (c)
+   \[
+   \frac{1}{11} \begin{bmatrix} 10 & -1-2i & -1-2i \\ -1+2i & 6 & -5i \\ -1+2i & -5 & 6 \end{bmatrix}
+   \]
+   
+   (d)
+   \[
+   \frac{1}{18} \begin{bmatrix} 11+2i & -8i & -11-2i \\ 2-2i & 10 & -2+2i \\ -5+2i & -4-12i & 5-2i \end{bmatrix}
+   \]

# 6.150 Find a unitary matrix U and a diagonal matrix D such that A = UDU*. In part (c) the given vectors are eigenvectors for A.

+   (a) \(\checkmark\) A = \(\begin{bmatrix} 2 & 1+i \\ 1-i & 1 \end{bmatrix}\) \\
+   (b) A = \(\begin{bmatrix} -1 & 1+3i \\ 1-3i & 1 \end{bmatrix}\) \\
+   (c) A = \(\frac{1}{8} \begin{bmatrix} 4 & 1-3i & -1+i \\ 1+3i & 11 & 2+i \\ -1-i & 2-i & 15 \end{bmatrix}\) \\
+   [2 - 1 - 3i, 1 + i], [-1 + 3i, -1 - 2i, -2 - i], [1 - i, 1 + i, 2 + i, 3i]’

6.151 \(\checkmark\) Let A be an m × n complex matrix and let c ∈ C. Prove that (cA)* = c̄(A*).

6.152 \(\checkmark\) λ be a complex eigenvalue for an n × n unitary matrix U. Show that |λ| = 1.

6.153 Prove that for all X and Y in C<sup>n</sup>, H(X, Y) = 1/4(|X + Y|<sup>2</sup> - |X - Y|<sup>2</sup> + i|X + iY|<sup>2</sup> - |X - iY|<sup>2</sup>)

6.154 Use Exercise 6.153 together with Definition 6.13 on page 412 that if A is unitary, then H(AX, AY) = H(X, Y) for all X, Y ∈ C<sup>n</sup>.

6.155 This exercise provides an alternate proof that A is unitary, A*A = I. \\
(a) \(\checkmark\) Suppose that A is an m × n matrix such that H(AZ, W) = 0 for all Z, W ∈ C<sup>n</sup>. Prove that A = 0. Hint: Let W = AZ. \\
(b) Use part (a) together with Exercise 6.154 to prove directly from Definition 6.13 on page 412 that if A is unitary, then A*A = I.

6.156 Let A be a Hermitian symmetric matrix. Let U be the image of T<sub>A</sub> and N the nullspace of A. (See Definition 3.2 on page 152.) Show that X ∈ N if and only if H(X, Y) = 0 for all Y ∈ U.

6.157 State and prove a generalization of the result stated in Exercise 6.156 relating the image and nullspace of A with those of A*.