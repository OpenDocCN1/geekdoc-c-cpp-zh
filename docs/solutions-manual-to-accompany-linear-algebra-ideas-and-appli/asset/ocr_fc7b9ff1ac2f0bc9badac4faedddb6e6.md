Thus, for example, \(X = [1, 2, 3]^t\) and \(Y = [7, 1, -3]^t\) are orthogonal because

\(X \cdot Y = 1 \cdot 7 + 2 \cdot 1 + 3 \cdot (-3) = 0\)

while \(Z = [1, 2, 3, 4, 5]^t\) and \(W = [1, 1, 1, 1]^t\) are not orthogonal because

\(Z \cdot W = 1 \cdot 1 + 2 \cdot 1 + 3 \cdot 1 + 4 \cdot 1 + 5 \cdot 1 = 15 \neq 0\)

Recall that coordinates in \(\mathbb{R}^n\) are defined by ordered bases. Specifically, if the coordinates are defined by the ordered basis \(\mathcal{B} = \{P_1, P_2, \dots, P_n\}\), then \(X\) has \(\mathcal{B}\) coordinate vector \(X' = [x'_1, x'_2, \dots, x'_n]^t\) if and only if

\(X = x'_1 P_1 + x'_2 P_2 + \dots + x'_n P_n\)

In \(\mathbb{R}^2\), the axes are perpendicular if and only if the basis vectors are orthogonal, that is, \(P_1 \cdot P_2 = 0\). In \(\mathbb{R}^3\), the axes are perpendicular if and only if each basis vector is orthogonal to both of the other two. In \(\mathbb{R}^n\) we make the following definition:

# Orthogonal/Orthonormal Bases and Coordinates

**Definition 6.4** A set \(\mathcal{B} = \{P_1, P_2, \dots, P_n\}\) of vectors in \(\mathbb{R}^n\) is **orthogonal** if none of the \(P_j = \mathbf{0}\) and \(P_i \cdot P_j = 0\) for \(i \neq j\). An orthogonal basis for a subspace \(\mathcal{W}\) of \(\mathbb{R}^n\) is an orthogonal set of vectors in \(\mathcal{W}\) that forms a basis for \(\mathcal{W}\).

The second part of the next example is intended as a review of some of the discussion in Section 3.5.

**EXAMPLE 6.5**
The set \(\mathcal{B} = \{P_1, P_2, P_3\}\), where the \(P_i\) are as stated below, forms an ordered basis for \(\mathbb{R}^3\). Show that this basis is orthogonal and find the \(\mathcal{B}\) coordinate vector \(X'\) for \(X = [1, 1, 1]^t\).

\(P_1 = [1, -1, 1]^t, \quad P_2 = [1, -1, -2]^t, \quad P_3 = [1, 1, 0]^t\)

**Solution.** To prove orthogonality we must show that each basis vector is perpendicular to every other basis vector. Thus, we compute

\(P_1 \cdot P_2 = [1, -1, 1]^t \cdot [1, -1, -2]^t = 1 \cdot 1 + (-1) \cdot (-1) + 1 \cdot (-2) = 0\)
\(P_1 \cdot P_3 = [1, -1, 1]^t \cdot [1, 1, 0]^t = 1 \cdot 1 + (-1) \cdot 1 + 1 \cdot 0 = 0\)
\(P_2 \cdot P_3 = [1, -1, -2]^t \cdot [1, 1, 0]^t = 1 \cdot 1 + (-1) \cdot 1 + (-2) \cdot 0 = 0\)

showing orthogonality.