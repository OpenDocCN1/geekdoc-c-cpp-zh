requires that the lighting model be applied to each fragment, hence, the name **per-fragment shading**. We will implement Phong shading through a fragment shader.

# ## 5.6 APPROXIMATION OF A SPHERE BY RECURSIVE SUBDIVISION

We have used the sphere as an example curved surface to illustrate shading calculations. However, the sphere is not an object supported within OpenGL, so we will generate approximations to a sphere using triangles through a process known as **recursive subdivision**, a technique we introduced in Chapter 2 for constructing the Sierpinski gasket. Recursive subdivision is a powerful technique for generating approximations to curves and surfaces to any desired level of accuracy. The sphere approximation provides a basis for us to write simple programs that illustrate the interactions between shading parameters and polygonal approximations to curved surfaces.

Our starting point is a tetrahedron, although we could start with any regular polyhedron whose facets could be divided initially into triangles\(^2\). The regular tetrahedron is composed of four equilateral triangles, determined by four vertices. We start with the four vertices (0, 0, 1), (0, \(2\sqrt{2}/3\), -1/3), (\(-\sqrt{6}/3\), \(-\sqrt{2}/3\), -1/3), and (\(\sqrt{6}/3\), \(-\sqrt{2}/3\), -1/3). All four lie on the unit circle, centered at the origin. (Exercise 5.6 suggests one method for finding these points.)

We get a first approximation by drawing a wireframe for the tetrahedron. We specify the four vertices as follows:

```
```cpp
point4 v[4] = {vec4(0.0, 0.0, 1.0, 1.0),
               vec4(0.0, 0.942809, -0.333333, 1.0),
               vec4(-0.816497, -0.471405, -0.333333, 1.0),
               vec4(0.816497, -0.471405, -0.333333, 1.0)};
```
```

We then put the vertices into an array

```
```cpp
point4 data[12];
```
```

so we can display the triangles using line loops. Each triangle adds three points to this array using the function

```
```cpp
static int k = 0;

void triangle(point4 a, point4 b, point4 c)
{
    data[k]= a;
```
```