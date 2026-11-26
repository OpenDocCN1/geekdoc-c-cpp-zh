The transpose of the inverse can be used to transform normals. A rotation matrix is defined by the fact that its transpose is its inverse. Substituting to get the normal transform, two transposes (or two inverses) give the original rotation matrix. Putting it all together, the original transform itself can also be used directly to transform normals under these circumstances.

Finally, fully renormalizing the normal produced is not always necessary. If only translations and rotations are concatenated together, the normal will not change length when transformed by the matrix, so no renormalizing is needed. If uniform scalings are also concatenated, the overall scale factor (if known, or extracted—Section 4.2.3) can be used to directly normalize the normals produced. For example, if we know that a series of scalings were applied that makes the object 5.2 times larger, then normals transformed directly by this matrix are renormalized by dividing them by 5.2.

Alternatively, to create a normal transform matrix that would produce normalized results, the original matrix’s 3 x 3 upper left part could be divided by this scale factor once. Not that this is not the same as dividing the entire matrix by this scale factor; instead, the surface normal is derived from the triangle’s edges (e.g., using the cross product of the triangle’s edges). Tangent vectors are different than normals in nature, and are always directly transformed by the original matrix.

# 4.1.8 Computation of Inverses

Inverses are needed in many cases, for example, when changing back and forth between coordinate systems. Depending on the available information about a transform, one of the following three methods of computing the inverse of a matrix can be used:

+   If the matrix is a single transform or a sequence of simple transforms with given parameters, then the matrix can be computed easily by “inverting the parameters” and the matrix order. For example, if M = T(i)R(o), then M⁻¹ = R(-o)T(-i). This is simple and preserves the accuracy of the transform, which is important when rendering huge worlds [1381].

+   If the matrix is known to be orthogonal, then M⁻¹ = Mᵀ, i.e., the transpose is the inverse. Any sequence of rotations is a rotation, and so is orthogonal.

+   If nothing is known, then the adjoint method, Cramer’s rule, LU decomposition, or Gaussian elimination could be used to compute the inverse. Cramer’s rule and the adjoint method are generally preferable, as they have fewer branch operations; “if” tests are good to avoid on modern architectures. See Section 4.1.7 on how to use the adjoint to invert transform normals.

The purpose of the inverse computation can also be taken into account when optimizing. For example, if the inverse is to be used for transforming vectors, then only the 3 x 3 upper left part of the matrix normally needs to be inverted (see the previous section).