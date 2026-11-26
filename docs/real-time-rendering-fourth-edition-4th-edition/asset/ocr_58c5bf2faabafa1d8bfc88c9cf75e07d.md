It is worth noting that while matrix concatenation is order-dependent, the matrices can be grouped as desired. For example, say that with **TRSp** you would like to compute the rigid-body motion transform **TR** once. It is valid to group these two matrices together, (**TR**)(**Sp**), and replace with the intermediate result. Thus, matrix concatenation is associative.

# ### 4.1.6  The Rigid-Body Transform

When a person grabs a solid object, say a pen from a table, and moves it to another location, perhaps to a shirt pocket, only the object’s orientation and location change, while the shape of the object generally is not affected. Such a transform, consisting of concatenations of only translations and rotations, is called a rigid-body transform. It has the characteristic of preserving lengths, angles, and handedness.

Any rigid-body matrix, **X**, can be written as the concatenation of a translation matrix, **T**(t), and a rotation matrix, **R**. Thus, **X** has the appearance of the matrix in Equation 4.17:

$$\mathbf{X}=\mathbf{T}(\mathbf{t})\mathbf{R}=\begin{pmatrix} r_{00} & r_{01} & r_{02} & t_x \\ r_{10} & r_{11} & r_{12} & t_y \\ r_{20} & r_{21} & r_{22} & t_z \\ 0 & 0 & 0 & 1 \end{pmatrix}.$$

The inverse of **X** is computed as $\mathbf{X}^{-1}=(\mathbf{T}(\mathbf{t})\mathbf{R})^{-1}=\mathbf{R}^{-1}\mathbf{T}(\mathbf{t})^{-1}=\mathbf{R}^{T}\mathbf{T}(-\mathbf{t})$.

Thus, to compute the inverse, the upper left 3 × 3 matrix of **R** is transposed, and the translation values of **T** change sign. These two new matrices are multiplied together in opposite order to obtain the inverse. Another way to compute the inverse of **X** is to consider **R** (making **R** appear as a 3 × 3 matrix) and **X** in the following notation (notation described on page 6 with Equation 1.2):

$$\vec{R}=\begin{pmatrix}\vec{r}_0 & \vec{r}_1 & \vec{r}_2\end{pmatrix},$$

$$\vec{X}=\begin{pmatrix}\vec{R} & \vec{t}\\ \mathbf{0}^{T} & 1\end{pmatrix}.$$

where $\vec{r}_0$ means the first column of the rotation matrix (i.e., the comma indicates any value from 0 to 2, while the second subscript is 0) and $\vec{r}_0$ is the first row of the column matrix. Note that **0** is a 3 × 1 column vector filled with zeros. Some calculations yield the inverse in the expression shown in Equation 4.19:

$$\mathbf{X}^{-1}=\begin{pmatrix} r_0 & r_1 & r_2 & -\bar{\mathbf{R}}\mathbf{t} \\ 0 & 0 & 0 & 1 \end{pmatrix}.$$