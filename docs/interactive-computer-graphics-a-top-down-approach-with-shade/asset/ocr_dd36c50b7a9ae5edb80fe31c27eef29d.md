```
$$\mathbf{e}_1 = (1, 0, 0)^T,$$
$$\mathbf{e}_2 = (0, 1, 0)^T,$$
$$\mathbf{e}_3 = (0, 0, 1)^T.$$
```

In other words, the 3-tuple (1, 0, 0) is the representation of the first basis vector. Consequently, rather than thinking in terms of abstract vectors, we can work with 3-tuples and we can write the representation of any vector v as a column matrix a or the 3-tuple \((\alpha_1, \alpha_2, \alpha_3)\), where

```
$$\mathbf{a} = \alpha_1 \mathbf{e}_1 + \alpha_2 \mathbf{e}_2 + \alpha_3 \mathbf{e}_3.$$
```

The basis 3-tuples \(\mathbf{e}_1, \mathbf{e}_2\), and \(\mathbf{e}_3\) are vectors in the familiar Euclidean space \(\mathbb{R}^3\). The vector space \(\mathbb{R}^3\) is equivalent (or **homomorphic**) to the vector space of our original geometric vectors. From a practical perspective, it is almost always easier to work with 3-tuples (or more generally n-tuples) than with other representations.

# ### 3.3.3.2 Change of Coordinate Systems

Frequently, we are required to find how the representation of a vector changes when we change the basis vectors. For example, in OpenGL, we specify our geometry using the coordinate system or frame that is natural for the model, which is known as the **object** or **model frame**. Models are then brought into the **world frame**. At some point, we want to know how these objects appear to the camera. It is natural at that point to convert from the world frame to the **camera** or **eye frame**. The conversion from the object frame to the eye frame is done by the model-view matrix.

Let's consider changing representations for vectors first. Suppose that \(\{v_1, v_2, v_3\}\) and \(\{u_1, u_2, u_3\}\) are two bases. Each basis vector in the second set can be represented in terms of the first basis (and vice versa). Hence, there exist nine scalar components, \(\{\gamma_{ij}\}\), such that

```
$$u_1 = \gamma_{11} v_1 + \gamma_{12} v_2 + \gamma_{13} v_3.$$
$$u_2 = \gamma_{21} v_1 + \gamma_{22} v_2 + \gamma_{23} v_3.$$
$$u_3 = \gamma_{31} v_1 + \gamma_{32} v_2 + \gamma_{33} v_3.$$
```

The \(3 \times 3\) matrix

```
$$\mathbf{M} = \left[ \begin{array}{ c c c } \gamma_{11} & \gamma_{12} & \gamma_{13} \\ \gamma_{21} & \gamma_{22} & \gamma_{23} \\ \gamma_{31} & \gamma_{32} & \gamma_{33} \end{array} \right]$$
```

is defined by these scalars, and

```
$$\left[ \begin{array}{ c } u_1 \\ u_2 \\ u_3 \end{array} \right] = \mathbf{M} \left[ \begin{array}{ c } v_1 \\ v_2 \\ v_3 \end{array} \right],$$
```