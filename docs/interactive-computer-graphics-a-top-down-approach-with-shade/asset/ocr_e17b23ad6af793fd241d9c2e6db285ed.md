If we are working in the space of 3-tuples (\(\mathbf{R}^3\)), rather than in an abstract setting, then we can associate \(v_1\), \(v_2\), and \(v_3\) with the unit basis in \(\mathbf{R}^3\):

```
\(\mathbf{e}_1 = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix}, \quad \mathbf{e}_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}, \quad \mathbf{e}_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}.\)
```

We can make this example a little more concrete by considering the following variant. Suppose that we are working with the default \((x, y, z)\) coordinate system, which happens to be orthogonal. We are given the three direction vectors whose representations are \((1, 0, 0)\), \((1, 0, 0)\), and \((1, 1, 1)\). Thus, the first vector points along the x-axis, the second points in a direction parallel to the plane \(z=0\), and the third points in a direction symmetric to the three basis directions. These three new vectors, although they are not mutually orthogonal, are linearly independent and thus form a basis for a new coordinate system that we can call the \(x'\), \(y'\), \(z'\) system. The original directions have representations in the \(x'\), \(y'\), \(z'\) system given by the columns of the matrix \(\mathbf{T}\).

# 3.3.4 Homogeneous Coordinates

The potential confusion between a vector and a point that we illustrated in Figure 3.23 still exists with a three-dimensional representation. Suppose that we start with the frame defined by the point \(P_0\) and the vectors \(v_1\), \(v_2\), and \(v_3\). Usually, our first inclination is to represent a point \(P\) located at \((x, y, z)\) with the column matrix

```
\(\mathbf{p} = \begin{bmatrix} x \\ y \\ z \end{bmatrix},\)
```

where \(x\), \(y\), and \(z\) are the components of the basis vectors for this point, so that

```
\(P = P_0 + xv_1 + yv_2 + zv_3.\)
```

If we represent the point this way, then its representation is of the same form as the vector

```
\(w = xv_1 + yv_2 + zv_3.\)
```

**Homogeneous coordinates** avoid this difficulty by using a four-dimensional representation for both points and vectors in three dimensions. In the frame specified by \((v_1, v_2, v_3, P_0)\), any point \(P\) can be written uniquely as

```
\(P = \alpha_1 v_1 + \alpha_2 v_2 + \alpha_3 v_3 + P_0.\)
```

If we agree to define the “multiplication” of a point by the scalars 0 and 1 as

```
\(0 \cdot P = \mathbf{0}, \quad 1 \cdot P = P,\)
```