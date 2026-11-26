
![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_94_0.png)

Figure 4.7. The Euler transform and how it relates to the way you change the head, pitch, and roll angles. The default view direction is shown, looking along the negative z-axis with the up direction along the y-axis.

These two world up vector choices is just a 90° rotation (and possibly a reflection) away, but not knowing which is assumed can lead to problems. In this volume we use a world direction of y-up unless otherwise noted.

We also want to point out that the camera's up direction in its view space has nothing in particular to do with the world's up direction. Roll your head and the view is tilted, with its world-space up direction differing from the world's. As another example, say the world uses y-up and our camera looks straight down at the terrain below, a bird's eye view. This orientation means the camera has pitched 90° forward, so that its up direction in world space is (0,1, −1). In this orientation the camera has no y-component in its view direction—to be up in world space, but “y is up” remains constant in view space, by definition.

While useful for small angle changes or viewer orientation, Euler angles have some other serious limitations. It is difficult to work with two sets of Euler angles in combination. For example, interpolation between one set and another is not a simple matter of interpolating each angle. In fact, two different sets of Euler angles can give the same orientation, so any interpolation should not rotate the object at all. These are some of the reasons that using alternate orientation representations such as quaternions, discussed later in this chapter, are worth pursuing. With Euler angles, you can also get something called gimbal lock, which will be explained next in Section 4.2.2.

### 4.2.2 Extracting Parameters from the Euler Transform

In some situations, it is useful to have a procedure that extracts the Euler parameters, $h$, $p$, and $r$, from an orthogonal matrix. This procedure is shown in Equation 4.22:

$$
\mathbf{E}(h, p, r) = \begin{pmatrix} e_{00} & e_{01} & e_{02} \\ e_{10} & e_{11} & e_{12} \\ e_{20} & e_{21} & e_{22} \end{pmatrix} = \mathbf{R}_z(r)\mathbf{R}_y(p)\mathbf{R}_x(h). \quad (4.22)
$$

Here we abandoned the $4 \times 4$ matrices for $3 \times 3$ matrices, since the latter provide all the necessary information for a rotation matrix. That is, the rest of the equivalent $4 \times 4$ matrix always contains zeros and a one in the lower right position.

Concatenating the three rotation matrices in Equation 4.22 yields

$$
\mathbf{E} = \begin{pmatrix} \cos r \cos h - \sin r \sin p \sin h & -\sin r \cos p & \cos r \sin h - \sin r \sin p \cos h \\ \sin r \cos h + \cos r \sin p \sin h & \cos r \cos p & \sin r \sin h - \cos r \sin p \cos h \\ -\cos p \sin h & \sin p & \cos p \cos h \end{pmatrix}. \quad (4.23)
$$

From this it is apparent that the pitch parameter is given by $\sin p = e_{21}$. Also, dividing $e_{01}$ by $e_{11}$, and similarly dividing $e_{02}$ by $e_{22}$, gives rise to the following extraction equations for the head and roll parameters:

$$
\frac{e_{01}}{e_{11}} = \frac{-\sin r}{\cos r} = -\tan r \quad \text{and} \quad \frac{e_{02}}{e_{22}} = \frac{-\sin h}{\cos h} = -\tan h. \quad (4.24)
$$

Thus, the Euler parameters $h$ (head), $p$ (pitch), and $r$ (roll) are extracted from a matrix $\mathbf{E}$ using the function $\text{atan2}(y,x)$ (see page 8 in Chapter 1) as in Equation 4.25:

$$
h = \text{atan2}(-e_{02}, e_{22}), \quad p = \arcsin(e_{21}), \quad r = \text{atan2}(-e_{01}, e_{11}). \quad (4.25)
$$

However, there is a special case we need to handle. If $\cos p = 0$, we have gimbal lock (Section 4.2.2) and rotation angles $r$ and $h$ will rotate around the same axis (though possibly in different directions, depending on whether the $p$ rotation angle was $-\pi/2$ or $\pi/2$), so only one angle needs to be derived. If we arbitrarily set $h = 0$ [1769], we get

$$
\mathbf{E} = \begin{pmatrix} \cos r & \sin r \cos p & \sin r \sin p \\ \sin r & \cos r \cos p & -\cos r \sin p \\ 0 & \sin p & \cos p \end{pmatrix}. \quad (4.26)
$$

Since $p$ does not affect the values in the first column, when $\cos p = 0$ we can use $\sin r / \cos r = \tan r = e_{10}/e_{00}$, which gives $r = \text{atan2}(e_{10}, e_{00})$.

Note that from the definition of arcsin, $-\pi/2 \le p \le \pi/2$, which means that if $\mathbf{E}$ was created with a value of $p$ outside this interval, the original parameter cannot be extracted. That $h$, $p$, and $r$ are not unique means that more than one set of the Euler parameters can be used to yield the same transform. More about Euler angle conversion can be found in Shoemake's 1994 article [1636]. The simple method outlined above can result in problems with numerical instability, which is avoidable at some cost in complexity [1362].

When you use Euler transforms, something called gimbal lock may occur [499, 1633]. This happens when rotations are made so that one degree of freedom is lost. For example, say the order of transforms is z/y/z. Consider a rotation of $\pi/2$ around just the y-axis, the second rotation performed. Doing so rotates the local z-axis to be aligned with the original x-axis, so that the final rotation around z is redundant.

Mathematically, we have already seen gimbal lock in Equation 4.26, where we assumed $\cos p = 0$, i.e., $p = \pm \pi/2 + 2\pi k$, where $k$ is an integer. With such a value of $p$, we have lost one degree of freedom since the matrix only depends on one angle, $r + h$ or $r - h$ (but not both at the same time).

While Euler angles are commonly presented as being in x/y/z order for modeling systems, a rotation around each local axis, other orderings are feasible. For example, z/y/y is used in animation and z/z/z in both animation and physics. All are valid ways of specifying three separate rotations. This last ordering, z/z/z, can be superior for some applications, as only when rotating $\pi$ radians around x (a half-rotation) does gimbal lock occur. There is no perfect sequence that avoids gimbal lock. Euler angles nonetheless are commonly used, as animators prefer curve editors to specify how angles change over time [499].

**EXAMPLE: CONSTRAINING A TRANSFORM.** Imagine you are holding a (virtual) wrench that is gripping a bolt. To get the bolt into place, you have to rotate the wrench around the x-axis. Now assume that your input device (mouse, VR gloves, space-ball, etc.) gives you a rotation matrix, i.e., a rotation for the movement of the wrench. The problem is that it is likely to be wrong to apply this transform to the wrench, which should rotate around only the x-axis. To restrict the input transform, called $\mathbf{P}$, to be a rotation around the x-axis, simply extract the Euler angles, $h$, $p$, and $r$, using the method described in this section, and then create a new matrix $\mathbf{R}_x(h)$. This is then the sought-after transform that will rotate the wrench around the x-axis (if $\mathbf{P}$ now contains such a movement).

### 4.2.3 Matrix Decomposition

Up to this point we have been working under the assumption that we know the origin and history of the transformation matrix we are using. This is often not the case.

For example, nothing more than a concatenated matrix may be associated with some transformed object. The task of retrieving various transforms from a concatenated matrix is called *matrix decomposition*.

There are many reasons to retrieve a set of transformations. Uses include:

- Extracting just the scaling factors for an object.
- Finding transforms needed by a particular system. (For example, some systems may not allow the use of an arbitrary 4 × 4 matrix.)
- Determining whether a model has undergone only rigid-body transforms.
- Interpolating between keyframes in an animation where only the matrix for the object is available.
- Removing shears from a rotation matrix.

We have already presented two decompositions, those of deriving the translation and rotation matrix for a rigid-body transformation (Section 4.1.6) and deriving the Euler angles from an orthogonal matrix (Section 4.2.2).

As we have seen, it is trivial to retrieve the translation matrix, as we simply need the elements in the last column of the 4 × 4 matrix. We can also determine if a reflection has occurred by checking whether the determinant of the matrix is negative. To separate out the rotation, scaling, and shears takes more determined effort.

Fortunately, there are several articles on this topic, as well as code available online. Thomas [1769] and Goldman [552, 553] each present somewhat different methods for various classes of transformations. Shoemake [1635] improves upon their techniques for affine matrices, as his algorithm is independent of frame of reference and attempts to decompose the matrix to obtain rigid-body transforms.

### 4.2.4 Rotation about an Arbitrary Axis

Sometimes it is convenient to have a procedure that rotates an entity by some angle around an arbitrary axis. Assume that the rotation axis, $\mathbf{r}$, is normalized and that a transform should be created that rotates $\theta$ radians around $\mathbf{r}$.

To do this, we first transform to a space where the axis around which we want to rotate is the x-axis. This is done with a rotation matrix, called $\mathbf{M}$. Then the actual rotation is performed, and we transform back using $\mathbf{M}^{-1}$ [314]. This procedure is illustrated in Figure 4.8.

To compute $\mathbf{M}$, we need to find two axes that are orthonormal both to $\mathbf{r}$ and to each other. We concentrate on finding the second axis, $\mathbf{s}$, knowing that the third axis, $\mathbf{t}$, will be the cross product of the first and the second axis, $\mathbf{t} = \mathbf{r} \times \mathbf{s}$. A numerically stable way to do this is to find the smallest component (in absolute value) of $\mathbf{r}$, and set it to 0. Swap the two remaining components, and then negate the first of them.
