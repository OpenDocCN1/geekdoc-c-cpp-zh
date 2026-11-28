# Derivation

We wish to solve for X

AX = B (1)

Perform singular value decomposition on A so that we have A = USV'. Then (1) can be rewritten

USV'X = B

Premultiplying by U' and remembering that U'U = I, we have

SV'X = U'B

Matrix S is diagonal and thus its inverse is easily calculated, and we have

V'X = S^-1 U'B

When we premultiply by V, remembering that VV' = I, the solution is

X = VS^-1 U'B (2)

See [M-5] svd() for more information on the SVD.

# Relationship to inversion

For a general discussion, see Relationship to inversion in [M-5] lusolve().

For an inverse based on the SVD, see [M-5] pinv(). pinv(A) amounts to svsolve(A, I(rows(A))). although pinv() has separate code that uses less memory.

# Tolerance

In (2) above, we are required to calculate the inverse of diagonal matrix S. The generalized solution is obtained by substituting zero for the ith diagonal element of S^-1, where the ith diagonal element of S is less than or equal to eta in absolute value. The default value of eta is

eta = epsilon(1) + rows(A) * max(S)

If you specify tol > 0, the value you specify is used to multiply eta. You may instead specify tol <= 0 and then the negative of the value you specify is used in place of eta; see [M-1] tolerance.