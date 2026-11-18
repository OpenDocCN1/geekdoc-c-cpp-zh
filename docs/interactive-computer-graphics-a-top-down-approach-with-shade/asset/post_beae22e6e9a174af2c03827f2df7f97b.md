
\[
A = \begin{bmatrix} \alpha_{11} & \alpha_{12} & \alpha_{13} & \alpha_{14} \\ \alpha_{21} & \alpha_{22} & \alpha_{23} & \alpha_{24} \\ \alpha_{31} & \alpha_{32} & \alpha_{33} & \alpha_{34} \\ 0 & 0 & 0 & 1 \end{bmatrix}.
\]

## 3.9.1 Translation

Translation displaces points to new positions defined by a displacement vector. If we move the point p to p' by displacing by a distance d, then

\[
p' = p + d.
\]

Looking at their homogeneous-coordinate forms

\[
p = \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix}, \quad p' = \begin{bmatrix} x' \\ y' \\ z' \\ 1 \end{bmatrix}, \quad d = \begin{bmatrix} \alpha_x \\ \alpha_y \\ \alpha_z \\ 0 \end{bmatrix},
\]

we see that these equations can be written component by component as

\[
x' = x + \alpha_x,
\]
\[
y' = y + \alpha_y,
\]
\[
z' = z + \alpha_z.
\]

This method of representing translation using the addition of column matrices does not combine well with our representations of other affine transformations. However, we can also get this result using the matrix multiplication:

\[
p' = Tp,
\]

where

\[
T = \begin{bmatrix} 1 & 0 & 0 & \alpha_x \\ 0 & 1 & 0 & \alpha_y \\ 0 & 0 & 1 & \alpha_z \\ 0 & 0 & 0 & 1 \end{bmatrix}.
\]

T is called the translation matrix. We sometimes write it as \(T(\alpha_x, \alpha_y, \alpha_z)\) to emphasize the three independent parameters.

It might appear that using a fourth fixed element in the homogeneous representation of a point is not necessary. However, if we use the three-dimensional forms

\[
q = \begin{bmatrix} x \\ y \\ z \end{bmatrix}, \qquad q' = \begin{bmatrix} x' \\ y' \\ z' \end{bmatrix},
\]

it is not possible to find a 3 x 3 matrix D such that \(q' = Dq\) for the given displacement vector d. For this reason, the use of homogeneous coordinates is often seen as a clever trick that allows us to convert the addition of column matrices in three dimensions to matrix-matrix multiplication in four dimensions.

We can obtain the inverse of a translation matrix either by applying an inversion algorithm or by noting that if we displace a point by the vector d, we can return to the original position by a displacement of -d. By either method, we find that

\[
T^{-1}(\alpha_x, \alpha_y, \alpha_z) = T(-\alpha_x, -\alpha_y, -\alpha_z) = \begin{bmatrix} 1 & 0 & 0 & -\alpha_x \\ 0 & 1 & 0 & -\alpha_y \\ 0 & 0 & 1 & -\alpha_z \\ 0 & 0 & 0 & 1 \end{bmatrix}.
\]

### 3.9.2 Scaling

For both scaling and rotation, there is a fixed point that is unchanged by the transformation. We let the fixed point be the origin, and we show how we can concatenate transformations to obtain the transformation for an arbitrary fixed point.

A scaling matrix with a fixed point of the origin allows for independent scaling along the coordinate axes. The three equations are

\[
x' = \beta_x x, \qquad y' = \beta_y y, \qquad z' = \beta_z z.
\]

These three equations can be combined in homogeneous form as

\[
p' = Sp,
\]

where

\[
S = S(\beta_x, \beta_y, \beta_z) = \begin{bmatrix} \beta_x & 0 & 0 & 0 \\ 0 & \beta_y & 0 & 0 \\ 0 & 0 & \beta_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}.
\]

As is true of the translation matrix, and, indeed, of all homogeneous coordinate transformations, the final row of the matrix does not depend on the particular transformation, but rather forces the fourth component of the transformed point to retain the value 1.

We obtain the inverse of a scaling matrix by applying the reciprocals of the scale factors:

\[
S^{-1}(\beta_x, \beta_y, \beta_z) = S\left(\frac{1}{\beta_x}, \frac{1}{\beta_y}, \frac{1}{\beta_z}\right).
\]

### 3.9.3 Rotation

We first look at rotation with a fixed point at the origin. There are three degrees of freedom corresponding to our ability to rotate independently about the three coordinate axes. We have to be careful, however, because matrix multiplication is not a commutative operation (Appendix C). Rotation about the x-axis by an angle \(\theta\) followed by rotation about the y-axis by an angle \(\phi\) does not give us the same result as the one that we obtain if we reverse the order of the rotations.

We can find the matrices for rotation about the individual axes directly from the results of the two-dimensional rotation that we developed in Section 3.7.2. We saw that the two-dimensional rotation was actually a rotation in three dimensions about the z-axis and that the points remained in planes of constant z. Thus, in three dimensions, the equations for rotation about the z-axis by an angle \(\theta\) are

\[
x' = x \cos \theta - y \sin \theta,
\]
\[
y' = x \sin \theta + y \cos \theta,
\]
\[
z' = z,
\]

or, in matrix form,

\[
\mathbf{p}' = \mathbf{R}_z \mathbf{p},
\]

where

\[
\mathbf{R}_z = \mathbf{R}_z(\theta) = \begin{bmatrix} \cos \theta & -\sin \theta & 0 & 0 \\ \sin \theta & \cos \theta & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}.
\]

We can derive the matrices for rotation about the x- and y-axes through an identical argument. If we rotate about the x-axis, then the x values are unchanged, and we have a two-dimensional rotation in which points rotate in planes of constant x; for rotation about the y-axis, the y values are unchanged. The matrices are

\[
\mathbf{R}_x = \mathbf{R}_x(\theta) = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & \cos \theta & -\sin \theta & 0 \\ 0 & \sin \theta & \cos \theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix},
\]

\[
\mathbf{R}_y = \mathbf{R}_y(\theta) = \begin{bmatrix} \cos \theta & 0 & \sin \theta & 0 \\ 0 & 1 & 0 & 0 \\ -\sin \theta & 0 & \cos \theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}.
\]

The signs of the sine terms are consistent with our definition of a positive rotation in a right-handed system.

Suppose that we let \(\mathbf{R}\) denote any of our three rotation matrices. A rotation by \(\theta\) can always be undone by a subsequent rotation by \(-\theta\); hence,

\[
\mathbf{R}^{-1}(\theta) = \mathbf{R}(-\theta).
\]

In addition, noting that all the cosine terms are on the diagonal and the sine terms are off-diagonal, we can use the trigonometric identities

\[
\cos(-\theta) = \cos \theta
\]
\[
\sin(-\theta) = -\sin \theta
\]

to find

\[
\mathbf{R}^{-1}(\theta) = \mathbf{R}^T(\theta).
\]

In Section 3.10.1, we show how to construct any desired rotation matrix, with a fixed point at the origin, as a product of individual rotations about the three axes

\[
\mathbf{R} = \mathbf{R}_z \mathbf{R}_y \mathbf{R}_x.
\]

Using the fact that the transpose of a product is the product of the transposes in the reverse order, we see that for any rotation matrix,

\[
\mathbf{R}^{-1} = \mathbf{R}^T.
\]

A matrix whose inverse is equal to its transpose is called an **orthogonal matrix**. Normalized orthogonal matrices correspond to rotations about the origin.

### 3.9.4 Shear

Although we can construct any affine transformation from a sequence of rotations, translations, and scalings, there is one more affine transformation—the **shear** transformation—that is of such importance that we regard it as a basic type rather than deriving it from the others. Consider a cube centered at the origin, aligned with the axes, and viewed from the positive z-axis, as shown in Figure 3.41. If we pull the top to the right and the bottom to the left, we shear the object in the x-direction. We note that neither the y nor the z values are changed by the shear, so we can call this operation x shear to distinguish it from shears of the cube in other possible directions.

![](img/35e619ad054ed9864569136343c33f02_195_0.png)

**FIGURE 3.41** Shear.

![](img/35e619ad054ed9864569136343c33f02_195_1.png)

**FIGURE 3.42** Computation of the shear matrix.

Using simple trigonometry on Figure 3.42, we see that each shear is characterized by a single angle \(\theta\); the equations for this shear are

\[
x' = x + y \cot \theta,
\]
\[
y' = y,
\]
\[
z' = z,
\]

leading to the shearing matrix

\[
\mathbf{H}_x(\theta) = \left[ \begin{array}{cccc} 1 & \cot \theta & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right].
\]

We can obtain the inverse by noting that we need to shear in only the opposite direction; hence,

\[
\mathbf{H}_x^{-1}(\theta) = \mathbf{H}_x(-\theta).
\]

Shearing in the x-direction followed by a shear in z-direction, leaves the y values unchanged and can be regarded as a shear in the x-z plane.

## 3.10 CONCATENATION OF TRANSFORMATIONS

In this section, we create examples of affine transformations by multiplying together, or *concatenating*, sequences of the basic transformations that we just introduced. Using this strategy is preferable to attempting to define an arbitrary transformation directly. The approach fits well with our pipeline architectures for implementing graphics systems.

Suppose that we carry out three successive transformations on a point \(\mathbf{p}\), creating a new point \(\mathbf{q}\). Because the matrix product is associative, we can write the sequence as
