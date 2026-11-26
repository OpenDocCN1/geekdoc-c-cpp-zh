process; if the element at the lower right (position (3,3)) is 1, no divides are necessary. Of course, if the system always does this division without testing for 1, then there is no extra cost.

A negative value on one or three of the components of **S** gives a type of *reflection matrix*, also called a *mirror matrix*. If only two scale factors are -1, then we will rotate \(\pi\) radians. It should be noted that a rotation matrix concatenated with a reflection matrix is also a reflection matrix:

\(\underbrace{\begin{pmatrix} \cos(\pi/2) & \sin(\pi/2) \\ -\sin(\pi/2) & \cos(\pi/2) \end{pmatrix}}_{\text{rotation}} \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}_{\text{reflection}} = \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}.\) (4.12)

Reflection matrices usually require special treatment when detected. For example, a triangle with vertices in a counterclockwise order will get a clockwise order when transformed by a reflection matrix. This order change can cause incorrect lighting and backface culling to occur. To detect whether a given matrix reflects in some manner, compute the determinant of the upper left 3 x 3 elements of the matrix. If the value is negative, the matrix is reflective. For example, the determinant of in Equation 4.12 is \(0 - 0 - (-1) - (-1) = -1\).

**Example Scaling in a Certain Direction.** The scaling matrix **S** scales along only the *x*-, *y*-, and *z*-axes. If scaling should be performed in other directions, a compound transform is needed. Assume that scaling should be done along the axes of the orthonormal, right-oriented vectors \(\mathbf{f}^x\), \(\mathbf{f}^y\), and \(\mathbf{f}^z\). First, construct the matrix **F**, to change the basis, as below:

\(\mathbf{F} = \begin{pmatrix} \mathbf{f}^x & \mathbf{f}^y & \mathbf{f}^z & \mathbf{0} \\ 0 & 0 & 0 & 1 \end{pmatrix}.\) (4.13)

The idea is to make the coordinate system given by the three axes coincide with the standard axes, then use the standard scaling matrix, and then transform back. The first step is carried out by multiplying with the transpose, i.e., the inverse, of **F**. Then the actual scaling is done, followed by a transform back. The transform is shown in Equation 4.14:

\(\mathbf{X} = \mathbf{F}\mathbf{S}(\mathbf{s})\mathbf{F}^T.\) (4.14)

# 4.1.4 Shearing

Another class of transforms is the set of shearing matrices. These can, for example, be used in games to distort an entire scene to create a psychedelic effect or otherwise warp a model's appearance. There are six basic shearing matrices, and they are denoted \(\mathbf{H}_{xy}(s)\), \(\mathbf{H}_{xz}(s)\), \(\mathbf{H}_{yx}(s)\), \(\mathbf{H}_{yz}(s)\), \(\mathbf{H}_{zx}(s)\), and \(\mathbf{H}_{zy}(s)\). The first subscript is used to denote which coordinate is being changed by the shear matrix, while the second