![](bbox=[0.256, 0.102, 0.735, 0.258])

# ## 2.2 DIMENSION

The term “dimension” has slightly different meanings in mathematics and in ordinary speech. Roughly, a mathematician would say that the dimension of some set is the smallest number of variables necessary to describe the set. Thus, to a mathematician, space is three-dimensional because the position of any point may be described using exactly three coordinates. These coordinates may be freely chosen, and different choices yield three different points. To a mathematician, a problem such as describing the flight of a cannon ball is at least six-dimensional: one must know the location of the cannon (x, y, and z coordinates), the direction the barrel was pointed (elevation and compass bearing), and the initial speed of the cannon ball. Thus, from this point of view, the physical reality of six dimensions is clear.

This concept of dimension is consistent with the notion that a plane should be two dimensional. Recall that in Section 1.1 we said that in R^3 two linearly independent elements X and Y span a plane through 0. This means that every element of the plane may be written as xX + yY for real numbers x and y.

Thus, it takes two numbers (x and y) to describe the general element of the plane (Figure 2.1, left). (We consider X and Y as fixed.) No fewer than two vectors can span a plane; the span of a single vector is a line. These comments suggest the following definition:

**Definition 2.4** The dimension of a vector space V is the smallest number of elements necessary to span V—that is, V has dimension n if there is a set {A1, A2, ..., An} of n elements in V whose span equals V, while no set of n − 1 or fewer elements of V spans V.

The dimension of a space puts limits on the number of linearly independent elements that can exist in the space. For example, it appears that any three vectors X, Y, and Z in R^3 are always linearly dependent (Figure 2.1, left).

In R^3, three non-coplanar vectors are linearly independent. (Figure 2.1, right.) Although the picture is difficult to draw, one feels that four vectors in R^3 must always be linearly dependent. What we observe for R^2 and R^3 suggests the following theorem, which is one of the fundamental theorems of linear algebra.