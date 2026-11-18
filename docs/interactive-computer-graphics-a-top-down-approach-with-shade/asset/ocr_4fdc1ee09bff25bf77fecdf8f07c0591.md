![](bbox=[0.06, 0.12, 0.4, 0.38])

# FIGURE 2.41 Three-dimensional Sierpinski gasket.

connect these midpoints as shown in Figure 2.42. There are now four smaller tetrahedrons, one for each of the original vertices, and another area in the middle that we will discard. Following our second approach to a single triangle, we will use recursive subdivision to subdivide the four tetrahedrons that we keep. Because the faces of a tetrahedron are the four triangles determined by its four vertices, at the end of the subdivisions, we can render each of the final tetrahedrons by drawing four triangles. Most of our code is almost same as in two dimensions. Our triangle routine now uses points in three dimensions rather than in two dimensions:

![](bbox=[0.73, 0.46, 0.9, 0.55])

# FIGURE 2.42 Subdivided tetrahedron.

```
#include "vec.h"
typedef vec3 point3;
void triangle(point3 a, point3 b, point3 c)
/* specify one triangle */
{
    static int i = 0;
    points[i] = a;
    i++;
    points[i] = b;
    i++;
    points[i] = c;
    i++;
}
```