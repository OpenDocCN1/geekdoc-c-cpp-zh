Within vec.h, the type vec2 is specified as a struct with two elements of type GLfloat. In OpenGL, we often use basic OpenGL types, such as GLfloat and GLint, rather than the corresponding C types float and int. These types are defined in the OpenGL header files and usually in the obvious way—for example,

```
typedef float GLfloat;
```

However, use of the OpenGL types allows additional flexibility for implementations where, for example, we might want to change floats to doubles without altering existing application programs.

The following code generates 5000 points starting with the vertices of a triangle that lie in the plane z = 0:

```
#include "vec.h" // include point types and operations
#include <stdlib.h> // includes random number generator
typedef vec2 point2; //defines a point2 type identical to a vec2
void init()
{
    const int NumPoints = 5000;
    point2 points[NumPoints];
    // A triangle in the plane z= 0
    point2 vertices[3]={point2(-1.0,-1.0), point2(0.0,1.0),
                        point2(1.0,-1.0)};
    // An arbitrary initial point inside the triangle
    points[0] = point2(0.25, 0.50);
    // compute and store NumPoints-1 new points
    for(int k = 1; k < NumPoints; k++)
    {
        int j = rand() % 3; // pick a vertex at random
        // Compute the point halfway between selected
        // vertex and previous point
        points[k] = (points[k-1]+vertices[j])/2.0;
    }
}
```

Note that because every point we generate must lie inside the triangle determined by these vertices, we know that none of the generated points will be clipped out.