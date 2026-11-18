A = \begin{bmatrix} \alpha_{11} & \alpha_{12} & \alpha_{13} & \alpha_{14} \\ \alpha_{21} & \alpha_{22} & \alpha_{23} & \alpha_{24} \\ \alpha_{31} & \alpha_{32} & \alpha_{33} & \alpha_{34} \\ 0 & 0 & 0 & 1 \end{bmatrix} .

# ## 3.9.1 Translation

Translation displaces points to new positions defined by a displacement vector. If we move the point p to p' by displacing by a distance d, then

p' = p + d .

Looking at their homogeneous-coordinate forms

p = \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix} , \quad p' = \begin{bmatrix} x' \\ y' \\ z' \\ 1 \end{bmatrix} , \quad d = \begin{bmatrix} \alpha_x \\ \alpha_y \\ \alpha_z \\ 0 \end{bmatrix} ,

we see that these equations can be written component by component as

x' = x + \alpha_x ,
y' = y + \alpha_y ,
z' = z + \alpha_z .

This method of representing translation using the addition of column matrices does not combine well with our representations of other affine transformations. However, we can also get this result using the matrix multiplication:

p' = Tp ,

where

T = \begin{bmatrix} 1 & 0 & 0 & \alpha_x \\ 0 & 1 & 0 & \alpha_y \\ 0 & 0 & 1 & \alpha_z \\ 0 & 0 & 0 & 1 \end{bmatrix} .

T is called the translation matrix. We sometimes write it as T(\alpha_x, \alpha_y, \alpha_z) to emphasize the three independent parameters.

It might appear that using a fourth fixed element in the homogeneous representation of a point is not necessary. However, if we use the three-dimensional forms