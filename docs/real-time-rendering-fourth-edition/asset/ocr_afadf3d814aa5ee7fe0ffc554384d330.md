![](bbox=[0.13, 0.1, 0.86, 0.25])

Figure 17.31. Phong tessellation construction illustrated using curves instead of surfaces, which means that p(u) is only a function of u instead of (u, v), and similarly for t1. Note that p(u) is first projected onto the tangent planes, which generates t0 and t1. After that, p'(u) is created by a linear interpolation form t0 and t1. At a final step, a shape factor alpha is used to blend between the base triangle and P'(u). In this example, we used alpha = 0.75.

# 17.2.5 Phong Tessellation

Boukeur and Alexa [182] presented a surface construction called Phong tessellation, which has many similarities with PN triangles, but is faster to evaluate and simpler to implement. Call the vertices of a base triangle p0, p1, and p2, and let the corresponding normalized normals be n0, n1, and n2. First, recall that a point on the base triangle at the barycentric coordinates (u, v) is computed as

```
p(u, v) = (u, v, 1 - u - v) . (p0, p1, p2). (17.48)
```

In Phong shading, the normals are interpolated over the flat triangle, also using the equation above, but with the points replaced by normals. Phong tessellation attempts to create a geometric version of Phong shading normal interpolation using repeated interpolation, which results in a Bézier triangle. For this discussion, we will refer to Figure 17.31. The first step is to create a function that projects a point q on the base triangle up to the tangent plane defined by a point and a normal. This is done as

```
t_i(q) = q - ((q - p_i) . n_i) n_i. (17.49)
```

Instead of using the triangle vertices to perform linear interpolation (Equation 17.48), linear interpolation is done using the function t_i, which results in

```
p*(u, v) = (u, v, 1 - u - v) . (t0(u, v), t1(u, v), t2(u, v)). (17.50)
```

To add some flexibility, a shape factor alpha is added that interpolates between the base triangle and Equation 17.50, which results in the final formula for Phong tessellation:

```
p_alpha(u, v) = (1 - alpha)p(u, v) + alpha p*(u, v). (17.51)
```

where alpha = 0.75 is a recommended setting [182]. The only information needed to generate this surface is the vertices and normals of the base triangle and a user-