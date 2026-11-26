
For example, nothing more than a concatenated matrix may be associated with some transformed object. The task of retrieving various transforms from a concatenated matrix is called matrix decomposition.

There are many reasons to retrieve a set of transformations. Uses include:

- Extracting just the scaling factors for an object.
- Finding transforms needed by a particular system. (For example, some systems may not allow the use of an arbitrary 4 x 4 matrix.)
- Determining whether a model has undergone only rigid-body transforms.
- Interpolating between keyframes in an animation where only the matrix for the object is available.
- Removing shears from a rotation matrix.

We have already presented two decompositions, those of deriving the translation and rotation matrix for a rigid-body transformation (Section 4.1.6) and deriving the Euler angles from an orthogonal matrix (Section 4.2.2).

As we have seen, it is trivial to retrieve the translation matrix, as we simply need the elements in the last column of the 4 x 4 matrix. We can also determine if a reflection has occurred by checking whether the determinant of the matrix is negative. To separate out the rotation, scaling, and shears takes more determined effort.

Fortunately, there are several articles on this topic, as well as code available online. Thomas [1769] and Goldman [552, 553] each present somewhat different methods for various classes of transformations. Shoemake [1635] improves upon their techniques for affine matrices, as his algorithm is independent of frame of reference and attempts to decompose the matrix to obtain rigid-body transforms.

## 4.2.4 Rotation about an Arbitrary Axis

Sometimes it is convenient to have a procedure that rotates an entity by some angle around an arbitrary axis. Assume that the rotation axis, r, is normalized and that a transform should be created that rotates α radians around r.

To do this, we first transform to a space where the axis around which we want to rotate is the x-axis. This is done with a rotation matrix, called M. Then the actual rotation is performed, and we transform back using M⁻¹ [314]. This procedure is illustrated in Figure 4.8.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_95_0.png)

**Figure 4.8.** Rotation about an arbitrary axis, **r**, is accomplished by finding an orthonormal basis formed by **r**, **s**, and **t**. We then align this basis with the standard basis so that **r** is aligned with the *x*-axis. The rotation around the *x*-axis is performed there, and finally we transform back.

To compute M, we need to find two axes that are orthonormal both to r and to each other. We concentrate on finding the second axis, s, knowing that the third axis, t, will be the cross product of the first and the second axis, t = r × s. A numerically stable way to do this is to find the smallest component (in absolute value) of r, and set it to 0. Swap the two remaining components, and then negate the first of them (in fact, either of the nonzero components could be negated). Mathematically, this is expressed as [784]:

$$\bar{\mathbf{s}}=\begin{cases}(0,-r_z,r_y),&\text{if }|r_x|\leq|r_y|\text{ and }|r_x|\leq|r_z|,\\(-r_z,0,r_x),&\text{if }|r_y|\leq|r_x|\text{ and }|r_y|\leq|r_z|,\\(-r_y,r_x,0),&\text{if }|r_z|\leq|r_x|\text{ and }|r_z|\leq|r_y|,
\end{cases}\tag{4.27}$$

$$\mathbf{s}=\frac{\bar{\mathbf{s}}}{\|\bar{\mathbf{s}}\|}.$$

$$\mathbf{t}=\mathbf{r}\times\mathbf{s}.$$

This guarantees that $\bar{\mathbf{s}}$ is orthogonal (perpendicular) to **r**, and that (**r**, **s**, **t**) is an orthonormal basis. Frisvad [496] presents a method without any branches in the code, which is faster but has lower accuracy. Max [1147] and Duff et al. [838] improve the accuracy of Frisvad’s method. Whichever technique is employed, these three vectors are used to create a rotation matrix:

$$\mathbf{M}=\begin{pmatrix}\mathbf{r}^{T}\\\mathbf{s}^{T}\\\mathbf{t}^{T}\end{pmatrix}.\tag{4.28}$$

This matrix transforms the vector **r** into the *x*-axis, **s** into the *y*-axis, and **t** into the *z*-axis. So, the final transform for rotating a $\alpha$ radians around the normalized vector **r** is then

$$\mathbf{X}=\mathbf{M}^{T}\mathbf{R}_{x}(\alpha)\mathbf{M}.\tag{4.29}$$

In words, this means that first we transform so that **r** is the *x*-axis (using **M**), then we rotate a $\alpha$ radians around this *x*-axis (using $\mathbf{R}_{x}(\alpha)$), and then we transform back using the inverse of **M**, which in this case is **M**$^{T}$ because **M** is orthogonal.

Another method for rotating around an arbitrary, normalized axis **r** by $\phi$ radians has been presented by Goldman [550]. Here, we simply present his transform:

$$\mathbf{R}=\begin{pmatrix}\cos\phi+(1-\cos\phi)r_x^2 &(1-\cos\phi)r_xr_y-r_z\sin\phi &(1-\cos\phi)r_xr_z+r_y\sin\phi\\(1-\cos\phi)r_xr_y+r_z\sin\phi &\cos\phi+(1-\cos\phi)r_y^2 &(1-\cos\phi)r_yr_z-r_x\sin\phi\\(1-\cos\phi)r_xr_z-r_y\sin\phi &(1-\cos\phi)r_yr_z+r_x\sin\phi &\cos\phi+(1-\cos\phi)r_z^2\end{pmatrix}.\tag{4.30}$$

In Section 4.3.2, we present yet another method for solving this problem, using quaternions. Also in that section are more efficient algorithms for related problems, such as rotation from one vector to another.

## 4.3 Quaternions

Although quaternions were invented back in 1843 by Sir William Rowan Hamilton as an extension to the complex numbers, it was not until 1985 that Shoemake [1633] introduced them to the field of computer graphics. Quaternions are used to represent rotations and orientations. They are superior to both Euler angles and matrices in several ways. Any three-dimensional orientation can be expressed as a single rotation around a particular axis. Given this axis & angle representation, translating to or from a quaternion is straightforward, while Euler angle conversion in either direction is challenging. Quaternions can be used for stable and constant interpolation of orientations, something that cannot be done well with Euler angles.

A complex number has a real and an imaginary part. Each is represented by two real numbers, the second real number being multiplied by \(\sqrt{-1}\). Similarly, quaternions have four parts. The first three values are closely related to axis of rotation, with the angle of rotation affecting all four parts (more about this in Section 4.3.2). Each quaternion is represented by four real numbers, each associated with a different part. Since quaternions have four components, we choose to represent them as vectors, but to differentiate them, we put a hat on them: \(\hat{\mathbf{q}}\). We begin with some mathematical background on quaternions, which is then used to construct a variety of useful transforms.

### 4.3.1 Mathematical Background

We start with the definition of a quaternion.

Definition. A quaternion \(\hat{\mathbf{q}}\) can be defined in the following ways, all equivalent.

```
\hat{\mathbf{q}} = (\mathbf{q}_v, q_w) = i q_x + j q_y + k q_z + q_w = \mathbf{q}_v + q_w,
\mathbf{q}_v = i q_x + j q_y + k q_z = (q_x, q_y, q_z),
i^2 = j^2 = k^2 = -1, \quad jk = -kj = i, \quad ki = -ik = j, \quad ij = -ji = k.
```

The variable \(q_w\) is called the real part of a quaternion, \(\hat{\mathbf{q}}\). The imaginary part is \(\mathbf{q}_v\), and \(i\), \(j\), and \(k\) are called imaginary units.

For the imaginary part, \(\mathbf{q}_v\), we can use all the normal vector operations, such as addition, scaling, dot product, cross product, and more. Using the definition of the quaternion, the multiplication operation between two quaternions, \(\hat{\mathbf{q}}\) and \(\hat{\mathbf{r}}\), is derived

1 In fairness, Robinson [1502] used quaternions in 1958 for rigid-body simulations.

as shown below. Note that the multiplication of the imaginary units is noncommutative.

### Multiplication:

```
\(\hat{\mathbf{q}}' = (i q_x + j q_y + k q_z + q_w)(i r_x + j r_y + k r_z + r_w)\)
\(= i(q_y r_z - q_z r_y + r_w q_z + q_w r_z)\)
\(+ j(q_z r_x - q_x r_z + r_w q_x + q_w r_y)\)
\(+ k(q_x r_y - q_y r_x + r_w q_y + q_w r_z)\)
\(+ q_w r_w - q_x r_x - q_y r_y - q_z r_z\)
\(= (\mathbf{q}_v \times \mathbf{r}_v + r_w \mathbf{q}_v + q_w \mathbf{r}_v, q_w r_w - \mathbf{q}_v \cdot \mathbf{r}_v).\)
```

As can be seen in this equation, we use both the cross product and the dot product to compute the multiplication of two quaternions.

Along with the definition of the quaternion, the definitions of addition, conjugate, norm, and an identity are needed:

### Addition:

```
\(\hat{\mathbf{q}} + \hat{\mathbf{r}} = (\mathbf{q}_v, q_w) + (\mathbf{r}_v, r_w) = (\mathbf{q}_v + \mathbf{r}_v, q_w + r_w).\)
```

### Conjugate:

```
\(\hat{\mathbf{q}}^* = (\mathbf{q}_v, q_w)^* = (-\mathbf{q}_v, q_w).\)
```

### Norm:

```
\(n(\hat{\mathbf{q}}) = \sqrt{\mathbf{q} \hat{\mathbf{q}}^*} = \sqrt{\hat{\mathbf{q}}^* \hat{\mathbf{q}}} = \sqrt{\mathbf{q}_v \cdot \mathbf{q}_v + q_w^2}\)
\(= \sqrt{q_x^2 + q_y^2 + q_z^2 + q_w^2}.\)
```

### Identity:

```
\(\hat{1} = (0, 1).\)
```

When \(n(\hat{\mathbf{q}}) = \sqrt{\mathbf{q} \hat{\mathbf{q}}^*}\) is simplified (result shown above), the imaginary parts cancel out and only a real part remains. The norm is sometimes denoted \(||\hat{\mathbf{q}}|| = n(\hat{\mathbf{q}})\) [1105]. A consequence of the above is that a multiplicative inverse, denoted by \(\hat{\mathbf{q}}^{-1}\), can be derived. The equation \(\hat{\mathbf{q}}^{-1} * \hat{\mathbf{q}} = \hat{\mathbf{q}} \hat{\mathbf{q}}^{-1} = 1\) must hold for the inverse (as is common for a multiplicative inverse). We derive a formula from the definition of the norm:

```
\(n(\hat{\mathbf{q}})^2 = \hat{\mathbf{q}} \hat{\mathbf{q}}^* \Longleftrightarrow \frac{\hat{\mathbf{q}} \hat{\mathbf{q}}^*}{n(\hat{\mathbf{q}})^2} = 1.\)
```

This gives the multiplicative inverse as shown below:

### Inverse:

```
\(\hat{\mathbf{q}}^{-1} = \frac{1}{n(\hat{\mathbf{q}})^2} \hat{\mathbf{q}}^*.\)
```

The formula for the inverse uses scalar multiplication, which is an operation derived from the multiplication seen in Equation 4.3.1: \(s \hat{\mathbf{q}} = (0, s)(\mathbf{q}_v, q_w) = (s \mathbf{q}_v, s q_w)\), and \(\hat{\mathbf{q}} s = (\mathbf{q}_v, q_w)(0, s) = (s \mathbf{q}_v, s q_w)\), which means that scalar multiplication is commutative: \(s \hat{\mathbf{q}} = \hat{\mathbf{q}} s = (s \mathbf{q}_v, s q_w)\).
