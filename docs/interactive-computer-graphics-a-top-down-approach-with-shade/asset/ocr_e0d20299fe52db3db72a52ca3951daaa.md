\(\mathbf{n} = \cos u \begin{bmatrix} \cos u \sin v \\ \cos u \cos v \\ \sin u \end{bmatrix} = (\cos u)\mathbf{p}.\)

We are interested in only the direction of n; thus, we can divide by cos u to obtain the unit normal to the sphere

**n** = **p**.

In Section 5.9, we use this result to shade a polygonal approximation to a sphere.

Within a graphics system, we usually work with a collection of vertices, and the normal vector must be approximated from some set of points close to the point where the normal is needed. The pipeline architecture of real-time graphics systems makes this calculation difficult because we process one vertex at a time, and thus the graphics system may not have the information available to compute the approximate normal at a given point. Consequently, graphics systems often leave the computation of normals to the user program.

In OpenGL, we will usually set up a normal as a vertex attribute by a mechanism such as

```
typedef normal vec4;
normal n = vec4(nx, ny, nz, 0.0);
```

and then send the normal as needed to a vertex shader as an attribute qualified variable.

![](bbox=[0.1, 0.52, 0.25, 0.66])

# ## 5.4.2 Angle of Reflection

Once we have calculated the normal at a point, we can use this normal and the direction of the light source to compute the direction of a perfect reflection. An ideal mirror is characterized by the following statement: The angle of incidence is equal to the angle of reflection. These angles are pictured in Figure 5.22. The angle of incidence is the angle between the normal and the light source (assumed to be a point source); the angle of reflection is the angle between the normal and the direction in which the light is reflected. In two dimensions, there is but a single angle satisfying the angle condition. In three dimensions, however, our statement is insufficient to compute the required angle: There is an infinite number of angles satisfying our condition. We must add the following statement: At a point p on the surface, the incoming light ray, the reflected light ray, and the normal at the point must all lie in the same plane. These two conditions are sufficient for us to determine r from n and l. Our primary interest is the direction, rather than the magnitude, of r. However, many of our rendering calculations will be easier if we deal with unit-length vectors. Hence, we assume that both l and n have been normalized such that

\(|\mathbf{l}| = |\mathbf{n}| = 1.\)