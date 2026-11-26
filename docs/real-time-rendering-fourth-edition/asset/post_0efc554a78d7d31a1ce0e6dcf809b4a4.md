
![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_105_0.png)

Figure 4.10. Unit quaternions are represented as points on the unit sphere. The function slerp is used to interpolate between the quaternions, and the interpolated path is a great arc on the sphere. Note that interpolating from \(\hat{\mathbf{q}}_i\) to \(\hat{\mathbf{q}}_2\) and interpolating from \(\hat{\mathbf{q}}_i\) to \(\hat{\mathbf{q}}_2\) are not the same thing, even though they arrive at the same orientation.

interpolating using several Euler angles. In practice, computing a slerp directly is an expensive operation involving calling trigonometric functions. Malshany [1114] discusses integrating quaternions into the rendering pipeline. He notes that the error in the orientation of a triangle is a maximum of 4 degrees for a 90 degree angle when, instead of using slerp, simply normalizing the quaternion in the pixel shader. This error rate can be acceptable when rasterizing a triangle. Li [1039, 1040] provides much faster incremental methods to compute slerps that do not sacrifice any accuracy. Eberly [406] presents a fast technique for computing slerps using just additions and multiplications.

When more than two orientations, say \(\hat{\mathbf{q}}_0, \hat{\mathbf{q}}_1, \dots, \hat{\mathbf{q}}_{n-1}\), are available, and we want to interpolate from \(\hat{\mathbf{q}}_0\) to \(\hat{\mathbf{q}}_1\) to \(\hat{\mathbf{q}}_2\), and so on until \(\hat{\mathbf{q}}_{n-1}\), slerp could be used in a straightforward fashion. Now, when we approach, say, \(\hat{\mathbf{q}}_i\), we would use \(\hat{\mathbf{q}}_{i-1}\) and \(\hat{\mathbf{q}}_i\) as arguments to slerp. After passing through \(\hat{\mathbf{q}}_i\), we would then use \(\hat{\mathbf{q}}_i\) and \(\hat{\mathbf{q}}_{i+1}\) as arguments to slerp. This will cause sudden jerks to appear in the orientation interpolation, which can be seen in Figure 4.10. This is similar to what happens when piecewise linearly interpolating; see the upper right part of Figure 17.3 on page 720. Some readers may wish to revisit the following paragraph after reading about splines in Chapter 17.

A better way to interpolate is to use some sort of spline. We introduce quaternions \(\hat{\mathbf{a}}_i\) and \(\hat{\mathbf{a}}_{i+1}\) between \(\hat{\mathbf{q}}_i\) and \(\hat{\mathbf{q}}_{i+1}\). Spherical cubic interpolation can be defined within the set of quaternions \(\hat{\mathbf{q}}_i, \hat{\mathbf{a}}_i, \hat{\mathbf{a}}_{i+1},\) and \(\hat{\mathbf{q}}_{i+1}\). Surprisingly, these extra quaternions are computed as shown below [404]:

```
\(\hat{\mathbf{a}}_i = \hat{\mathbf{q}}_i \exp \left[ \frac{\log(\hat{\mathbf{q}}_i^{-1}\hat{\mathbf{q}}_{i+1}) + \log(\hat{\mathbf{q}}_i^{-1}\hat{\mathbf{q}}_{i+1})}{4} \right]. \quad (4.54)\)
```

Shoemake [1633] gives another derivation.

The \(\hat{\mathbf{q}}_i\) and \(\hat{\mathbf{a}}_i\) will be used to spherically interpolate the quaternions using a smooth cubic spline, as shown in Equation 4.55:

```
\(\mathbf{squad}(\hat{\mathbf{q}}_i, \hat{\mathbf{q}}_{i+1}, \hat{\mathbf{a}}_i, \hat{\mathbf{a}}_{i+1}, t) = \mathbf{slerp}(\mathbf{slerp}(\hat{\mathbf{q}}_i, \hat{\mathbf{q}}_{i+1}, t), \mathbf{slerp}(\hat{\mathbf{a}}_i, \hat{\mathbf{a}}_{i+1}, t), 2t(1 - t)). (4.55)\)
```

As can be seen above, the squad function is constructed from repeated spherical interpolation using slerp (Section 17.1.1 for information on repeated linear interpolation for points). The interpolation will pass through the initial orientations \(\mathbf{q}_i\), \(i \in [0, \dots, n-1]\), but not through \(\hat{\mathbf{a}}_i\)—these are used to indicate the tangent orientations at the initial orientations.

## Rotation From One Vector to Another

A common operation is transforming from one direction \(\mathbf{s}\) to another direction \(\mathbf{t}\) via the shortest path possible. The mathematics of quaternions simplifies this procedure greatly, and shows the close relationship the quaternion has with this representation. First, normalize \(\mathbf{s}\) and \(\mathbf{t}\). Then compute the unit rotation axis, called \(\mathbf{u}\), which is computed as \(\mathbf{u} = (\mathbf{s} \times \mathbf{t}) / ||\mathbf{s} \times \mathbf{t}||\). Next, \(e = \mathbf{s} \cdot \mathbf{t} = \cos(2\phi)\) and \(||\mathbf{s} \times \mathbf{t}|| = \sin(2\phi)\), where \(2\phi\) is the angle between \(\mathbf{s}\) and \(\mathbf{t}\). The quaternion that represents the rotation from \(\mathbf{s}\) to \(\mathbf{t}\) is then \(\hat{\mathbf{q}} = (\sin \phi \mathbf{u}, \cos \phi)\). In fact, simplifying \(\hat{\mathbf{q}} = (\frac{\sin \phi}{||\mathbf{s} \times \mathbf{t}||}(\mathbf{s} \times \mathbf{t}), \cos \phi)\), using the half-angle relations and the trigonometric identity, gives [197]

```
\(\hat{\mathbf{q}} = (\mathbf{q}_v, q_w) = \left( \frac{1}{\sqrt{2(1+e)}} (\mathbf{s} \times \mathbf{t}), \frac{\sqrt{2(1+e)}}{2} \right). (4.56)\)
```

Directly generating the quaternion in this fashion (versus normalizing the cross product \(\mathbf{s} \times \mathbf{t}\)) avoids numerical instability when \(\mathbf{s}\) and \(\mathbf{t}\) point in nearly the same direction [1197]. Stability problems appear for both methods when \(\mathbf{s}\) and \(\mathbf{t}\) point in opposite directions, as a division by zero occurs. When this special case is detected, any rotation perpendicular to \(\mathbf{s}\) can be used to rotate to \(\mathbf{t}\).

Sometimes a rotational matrix representation of a rotation from \(\mathbf{s}\) to \(\mathbf{t}\). After some algebra and trigonometric simplification of Equation 4.46, the rotation matrix becomes [1233]

```
\(\mathbf{R}(\mathbf{s}, \mathbf{t}) = \begin{pmatrix} e + h v_x^2 & h v_x v_y - v_z & h v_x v_z + v_y & 0 \\ h v_x v_y + v_z & e + h v_y^2 & h v_y v_z - v_x & 0 \\ h v_x v_z - v_y & h v_y v_z + v_x & e + h v_z^2 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}. (4.57)\)
```

In this equation, we have used the following intermediate calculations:

```
\(\mathbf{v} = \mathbf{s} \times \mathbf{t}, e = \cos(2\phi) = \mathbf{s} \cdot \mathbf{t}, h = \frac{1 - \cos(2\phi)}{\sin^2(2\phi)} = \frac{1 - e}{\mathbf{v} \cdot \mathbf{v}} = \frac{1}{1 + e}. (4.58)\)
```

As can be seen, all square roots and trigonometric functions have disappeared due to the simplifications, and so this is an efficient way to create the matrix. Note that the structure of Equation 4.57 is like that of Equation 4.30, and note how this latter form does not need trigonometric functions.

Note that care must be taken when s and t are parallel or near parallel, because then ||s x t|| ≈ 0. If φ ≈ 0, then we can return the identity matrix. However, if 2φ ≈ π, then we can rotate π radians around any axis. This axis can be found as the cross product between s and any other vector that is not parallel to s (Section 4.2.4). Möller and Hughes use Householder matrices to handle this special case in a different way [1293].

## 4.4 Vertex Blending

Imagine that an arm of a digital character is animated using two parts, a forearm and an upper arm, as shown to the left in Figure 4.11. This model could be animated using rigid-body transforms (Section 4.1.6). However, then the joint between these two parts will not resemble a real elbow. This is because two separate objects are used, and therefore, the joint consists of overlapping parts from these two separate objects. Clearly, it would be better to use just one single object. However, static model parts do not address the problem of making the joint flexible.

Vertex blending is one popular solution to this problem [1037, 1903]. This technique has several other names, such as linear-blend skinning, enveloping, or skeleton-subspace

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_107_0.png)

Figure 4.11. An arm consisting of a forearm and an upper arm is animated using rigid-body transforms of two separate objects to the left. The show does not appear realistic. To the right, vertex blending is used on one single object. The next-to-rightmost arm illustrates what happens when a simple skin directly joins the two parts to cover the elbow. The rightmost arm illustrates what happens when vertex blending is used, and some vertices are blended with different weights: (2/3,1/3) means that 2/3 of the vertex position comes from the upper arm and 1/3 comes from the lower arm. There is also shown a drawback of vertex blending in the rightmost illustration. Here, folding in the inner part of the elbow is visible. Better results can be achieved with more bones, and with more carefully selected weights.
