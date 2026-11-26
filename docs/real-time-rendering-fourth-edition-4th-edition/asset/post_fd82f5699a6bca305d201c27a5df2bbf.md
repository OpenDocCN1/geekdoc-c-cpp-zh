
The following collection of rules are simple to derive from the definitions:

### Conjugate rules:

(q*)* = q,

(q + r)* = q* + r*,

(qr)* = r* q*.

### Norm rules:

n(q*) = n(q),

n(qr) = n(q)n(r).

### Laws of Multiplication:

Linearity:

p(sq + tr) = spq + tpr,

(sp + tq)r = spr + tqr.

### Associativity:

p(qr) = (pq)r.

A unit quaternion, q = (qv, qw), is such that n(q) = 1. From this it follows that q may be written as

q̂ = (sin φ uq, cos φ) = sin φ uq + cos φ,

for some three-dimensional vector uq, such that ||uq|| = 1, because

n(q̂) = n(sin φ uq, cos φ) = √(sin²φ (uq · uq) + cos²φ)
= √(sin²φ + cos²φ) = 1

if and only if uq · uq = 1, ||uq||² = 1. As will be seen in the next section, unit quaternions are perfectly suited for creating rotations and orientations in a most efficient way. But before that, some extra operations will be introduced for unit quaternions.

For complex numbers, a two-dimensional unit vector can be written as cos φ + i sin φ = e^(i φ). The equivalent for quaternions is

q̂ = sin φ uq + cos φ = e^(φ uq).

The log and the power functions for unit quaternions follow from Equation 4.41:

### Logarithm: log(q̂) = log(e^(φ uq)) = φ uq,

### Power: q̂^t = (sin φ uq + cos φ)^t = e^(t φ uq) = sin(φ t) uq + cos(φ t).

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_99_0.png)

**Figure 4.9.** Illustration of the rotation transform represented by a unit quaternion, \(\hat{\mathbf{q}} = (\sin\phi\mathbf{u}_q,\ \cos\phi)\). The transform rotates \(2\phi\) radians around the axis \(\mathbf{u}_q\).

## 4.3.2 Quaternion Transforms

We will now study a subclass of the quaternion set, namely those of unit length, called *unit quaternions*. The most important fact about unit quaternions is that they can represent any three-dimensional rotation, and that this representation is extremely compact and simple.

Now we will describe what makes unit quaternions so useful for rotations and orientations. First, put the four coordinates of a point or vector \(\mathbf{p} = (p_x\ p_y\ p_z\ p_w)^T\) into the components of a quaternion \(\hat{\mathbf{p}}\), and assume that we have a unit quaternion \(\hat{\mathbf{q}} = (\sin\phi\mathbf{u}_q,\ \cos\phi)\). One can prove that

\[\hat{\mathbf{q}}\hat{\mathbf{p}}\hat{\mathbf{q}}^{-1}\tag{4.43}\]

rotates \(\hat{\mathbf{p}}\) (and thus the point \(\mathbf{p}\)) around the axis \(\mathbf{u}_q\) by an angle \(2\phi\). Note that since \(\hat{\mathbf{q}}\) is a unit quaternion, \(\hat{\mathbf{q}}^{-1} = \hat{\mathbf{q}}^*\). See **Figure 4.9**.

Any nonzero real multiple of \(\hat{\mathbf{q}}\) also represents the same transform, which means that \(\hat{\mathbf{q}}\) and \(-\hat{\mathbf{q}}\) represent the same rotation. That is, negating the axis, \(\mathbf{u}_q\), and the real part, \(q_w\), creates a quaternion that rotates exactly as the original quaternion does. It also means that the extraction of a quaternion from a matrix can return either \(\hat{\mathbf{q}}\) or \(-\hat{\mathbf{q}}\).

Given two unit quaternions, \(\hat{\mathbf{q}}\) and \(\hat{\mathbf{r}}\), the concatenation of first applying \(\hat{\mathbf{q}}\) and then \(\hat{\mathbf{r}}\) to a quaternion, \(\hat{\mathbf{p}}\) (which can be interpreted as a point \(\mathbf{p}\)), is given by **Equation 4.44**:

\[\hat{\mathbf{r}}(\hat{\mathbf{q}}\hat{\mathbf{p}}\hat{\mathbf{q}}^*)\hat{\mathbf{r}} = (\hat{\mathbf{r}}\hat{\mathbf{q}})\hat{\mathbf{p}}(\hat{\mathbf{r}}\hat{\mathbf{q}})^* = \hat{\mathbf{c}}\hat{\mathbf{p}}\hat{\mathbf{c}}^*\tag{4.44}\]

Here, \(\hat{\mathbf{c}} = \hat{\mathbf{r}}\hat{\mathbf{q}}\) is the unit quaternion representing the concatenation of the unit quaternions \(\hat{\mathbf{q}}\) and \(\hat{\mathbf{r}}\).

### *Matrix Conversion*

Since one often needs to combine several different transforms, and most of them are in matrix form, a method is needed to convert **Equation 4.43** into a matrix. A quaternion, $\mathbf{q}$ can be converted into a matrix $\mathbf{M}^q$, as expressed in Equation 4.45 [1633, 1634]:

$$\mathbf{M}^q = \begin{pmatrix} 1 - s(q_y^2 + q_z^2) & s(q_x q_y - q_w q_z) & s(q_x q_z + q_w q_y) & 0 \\ s(q_x q_y + q_w q_z) & 1 - s(q_x^2 + q_z^2) & s(q_y q_z - q_w q_x) & 0 \\ s(q_x q_z - q_w q_y) & s(q_y q_z + q_w q_x) & 1 - s(q_x^2 + q_y^2) & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}. \tag{4.45}$$

Here, the scalar is $s = 2/(n(\mathbf{q}))^2$. For unit quaternions, this simplifies to

$$\mathbf{M}^q = \begin{pmatrix} 1 - 2(q_y^2 + q_z^2) & 2(q_x q_y - q_w q_z) & 2(q_x q_z + q_w q_y) & 0 \\ 2(q_x q_y + q_w q_z) & 1 - 2(q_x^2 + q_z^2) & 2(q_y q_z - q_w q_x) & 0 \\ 2(q_x q_z - q_w q_y) & 2(q_y q_z + q_w q_x) & 1 - 2(q_x^2 + q_y^2) & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}. \tag{4.46}$$

Once the quaternion is constructed, *no trigonometric functions* need to be computed, so the conversion process is efficient in practice.

The reverse conversion, from an orthogonal matrix, $\mathbf{M}^q$, into a unit quaternion, $\mathbf{q}$, is a bit more involved. Key to this process are the following differences made from the matrix in Equation 4.46:

$$\begin{aligned} m_{21}^q - m_{12}^q &= 4q_w q_x, \\ m_{02}^q - m_{20}^q &= 4q_w q_y, \\ m_{10}^q - m_{01}^q &= 4q_w q_z. \end{aligned} \tag{4.47}$$

The implication of these equations is that if $q_w$ is known, the values of the vector $\mathbf{v}_q$ can be computed, and thus $\mathbf{q}$ derived. The trace of $\mathbf{M}^q$ is calculated by

$$\begin{aligned} \operatorname{tr}(\mathbf{M}^q) &= 4 - 2s(q_x^2 + q_y^2 + q_z^2) = 4\left(1 - \frac{q_x^2 + q_y^2 + q_z^2}{q_x^2 + q_y^2 + q_z^2 + q_w^2}\right) \\ &= \frac{4q_w^2}{q_x^2 + q_y^2 + q_z^2 + q_w^2} = \frac{4q_w^2}{(n(\mathbf{q}))^2}. \end{aligned} \tag{4.48}$$

This result yields the following conversion for a unit quaternion:

$$\begin{aligned} q_w &= \frac{1}{2}\sqrt{\operatorname{tr}(\mathbf{M}^q)}, & q_x &= \frac{m_{21}^q - m_{12}^q}{4q_w}, \\ q_y &= \frac{m_{02}^q - m_{20}^q}{4q_w}, & q_z &= \frac{m_{10}^q - m_{01}^q}{4q_w}. \end{aligned} \tag{4.49}$$

To have a numerically stable routine [1634], divisions by small numbers should be avoided. Therefore, first set $t = q_w^2 - q_x^2 - q_y^2 - q_z^2$, from which it follows that

$$\begin{aligned} m_{00} &= t + 2q_x^2, \\ m_{11} &= t + 2q_y^2, \\ m_{22} &= t + 2q_z^2, \\ u &= m_{00} + m_{11} + m_{22} = t + 2q_w^2, \end{aligned} \tag{4.50}$$

which in turn implies that the largest of \(m_{00}\), \(m_{11}\), \(m_{22}\), and \(u\) determine which of \(q_x\), \(q_y\), \(q_z\), and \(q_w\) is largest. If \(q_w\) is largest, then Equation 4.49 is used to derive the quaternion. Otherwise, note that the following holds:

\(4q_x^2 = +m_{00} - m_{11} - m_{22} + m_{33},\)
\(4q_y^2 = -m_{00} + m_{11} - m_{22} + m_{33},\)
\(4q_z^2 = -m_{00} - m_{11} + m_{22} + m_{33},\)
\(4q_w^2 = \text{tr}(\mathbf{M}^T).\)

The appropriate equation of the ones above is then used to compute the largest of \(q_x\), \(q_y\), and \(q_z\), after which Equation 4.47 is used to calculate the remaining components of \(\hat{\mathbf{q}}\). Schuler [1588] presents a variant that is branchless but uses four square roots instead.

### *Spherical Linear Interpolation*

Spherical linear interpolation is an operation that, given two unit quaternions, \(\hat{\mathbf{q}}\) and \(\hat{\mathbf{r}}\), and a parameter \(t \in [0, 1]\), computes an interpolated quaternion. This is useful for animating objects, for example. It is not as useful for interpolating camera orientations, as the camera's "up" vector can become tilted during the interpolation, usually a disturbing effect.

The algebraic form of this operation is expressed by the composite quaternion, \(\hat{\mathbf{s}}\), below:

\(\hat{\mathbf{s}}(\hat{\mathbf{q}}, \hat{\mathbf{r}}, t) = (\hat{\mathbf{r}}\hat{\mathbf{q}}^{-1})^t \hat{\mathbf{q}}.\)

However, for software implementations, the following form, where slerp stands for spherical linear interpolation, is much more appropriate:

\(\hat{\mathbf{s}}(\hat{\mathbf{q}}, \hat{\mathbf{r}}, t) = \text{slerp}(\hat{\mathbf{q}}, \hat{\mathbf{r}}, t) = \frac{\sin(\phi(1-t))}{\sin\phi}\hat{\mathbf{q}} + \frac{\sin(\phi t)}{\sin\phi}\hat{\mathbf{r}}.\)

To compute \(\phi\), which is needed in this equation, the following fact can be used: \(\cos\phi = q_x r_x + q_y r_y + q_z r_z + q_w r_w\) [325]. For \(t \in [0, 1]\), the slerp function computes (unique\(^2\)) interpolated quaternions that together constitute the shortest arc on a four-dimensional unit sphere from \(\mathbf{q}\) (\(t=0\)) to \(\mathbf{r}\) (\(t=1\)). The arc is located on the circle that is formed from the intersection between the plane given by \(\hat{\mathbf{q}}\), \(\hat{\mathbf{r}}\), and the origin, and the four-dimensional unit sphere. This is illustrated in Figure 4.10. The computed rotation quaternion rotates around a fixed axis at constant speed. A curve such as this, that has constant speed and thus zero acceleration, is called a *geodesic curve* [229]. A *great circle* on the sphere is generated as the intersection of a plane through the origin and the sphere, and part of such a circle is called a *great arc*.

The slerp function is perfectly suited for interpolating between two orientations and it behaves well (fixed axis, constant speed). This is not the case with when
