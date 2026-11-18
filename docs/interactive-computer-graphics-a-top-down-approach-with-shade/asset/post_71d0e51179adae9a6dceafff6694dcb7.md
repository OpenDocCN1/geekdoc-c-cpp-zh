
We create vertex-array and buffer objects exactly as with the two-dimensional version and can use the same display function.

One problem with the three-dimensional gasket that we did not have with the two-dimensional gasket occurs because points are not restricted to a single plane; thus, it may be difficult to envision the three-dimensional structure from the two-dimensional image displayed, especially if we render each point in the same color.

To get around this problem, we can add a more sophisticated color-setting process to our shaders, one that makes the color of each point depend on that point's location. We can map the color cube to the default view volume by noting that both are cubes but whereas x, y, and z range from –1 to 1, each color component must be between 0 and 1. If we use the mapping

r = \frac{1 + x}{2},
g = \frac{1 + y}{2},
b = \frac{1 + z}{2},

every point in the viewing volume maps to a distinct color. In the vertex shader, we can set the color using the components of vPosition, so our shader becomes

```
in vec4 vPosition;
out vec4 color;

void main()
{
    color = vec4((1.0 + vPosition.xyz)/2.0, 1.0);
    gl_Position = vPosition;
}
```

This color is output to the rasterizer so the fragment shader can use it as input to set the color of a fragment, so the fragment shader becomes

```
in vec4 color;
void main()
{
    gl_FragColor = color;
}
```

Figure 2.41 shows that if we generate enough points, the resulting figure will look like the initial tetrahedron with increasingly smaller tetrahedrons removed.

## 2.10.2 Use of Polygons in Three Dimensions

There is a more interesting approach to the three-dimensional Sierpinski gasket that uses both polygons and subdivision of a tetrahedron into smaller tetrahedrons. Suppose that we start with a tetrahedron and find the midpoints of its six edges and connect these midpoints as shown in Figure 2.42. There are now four smaller tetrahedrons, one for each of the original vertices, and another area in the middle that we will discard. Following our second approach to a single triangle, we will use recursive subdivision to subdivide the four tetrahedrons that we keep. Because the faces of a tetrahedron are the four triangles determined by its four vertices, at the end of the subdivisions, we can render each of the final tetrahedrons by drawing four triangles. Most of our code is almost same as in two dimensions. Our triangle routine now uses points in three dimensions rather than in two dimensions:

![](img/35e619ad054ed9864569136343c33f02_124_0.png)

FIGURE 2.41 Three-dimensional Sierpinski gasket.

![](img/35e619ad054ed9864569136343c33f02_124_1.png)

FIGURE 2.42 Subdivided tetrahedron.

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

We draw each tetrahedron, coloring each face with a different color by using the following function:

```
void tetra(point3 a, point3 b, point3 c, point3 d)
{
    triangle(a, b, c);
    triangle(a, c, d);
    triangle(a, d, b);
    triangle(b, d, c);
}
```

We subdivide a tetrahedron in a manner similar to subdividing a triangle.
Our code for divide_triangle does the same:

```
void divide_tetra(point3 a, point3 b, point3 c, point3 d, int m)
{
    if (m > 0)
    {
        point3 mid[6];

        // compute six midpoints
        mid[0] = (a + b)/2.0;
        mid[1] = (a + c)/2.0;
        mid[2] = (a + d)/2.0;
        mid[3] = (b + c)/2.0;
        mid[4] = (c + d)/2.0;
        mid[5] = (b + d)/2.0;

        // create 4 tetrahedrons by subdivision
        divide_tetra(a, mid[0], mid[1], mid[2], m-1);
        divide_tetra(mid[0], b, mid[3], mid[5], m-1);
        divide_tetra(mid[1], mid[3], c, mid[4], m-1);
        divide_tetra(mid[2], mid[5], mid[4], d, m-1);
    }
    else tetra(a,b,c,d); /* draw tetrahedron at end of recursion */
}
```

We can now start with four vertices and do n subdivisions as follows:

```
divide_tetra(v[0], v[1], v[2], v[3], n);
```

There are two more problems that we must address before we have a useful three-dimensional program. The first is how to deal with color. If we use just a single color as in our first example, we won't be able to see any of the three-dimensional structure. Alternately, we could use the approach of our last example of letting the color of each fragment be determined by where the point is located in three dimensions. But we would prefer to use a small number of colors and color the face of each triangle with one of these colors. We can set this scheme by choosing some base colors in the application, such as

```
typedef vec3 color3;
color3 base_colors[4] = {color3(1.0, 0.0, 0.0), color3(0.0, 1.0, 0.0),
color3(0.0, 0.0, 1.0), color3(0.0, 0.0, 0.0)};
```

and then assigning colors to each point as it is generated. We set a color index as we generate the triangles

```
int colorindex;
void tetra(point3 a, point3 b, point3 c, point3 d)
{
 colorindex = 0;
 triangle(a,b,c);
 colorindex = 1;
 triangle(a,c,d);
 colorindex = 2;
 triangle(a,d,b);
 colorindex = 3;
 triangle(b,d,c);
}
```

and then form a color array with a color for each point:

```
color3 colors[NumVertices];
int i = 0; // number of vertices
void triangle(point3 a, point3 b, point3 c)
/* specify one triangle */
{
 colors[i] = base_colors[colorindex];
 points[i] = a;
 i++;
 colors[i] = base_colors[colorindex];
 points[i] = b;
 i++;
 colors[i] = base_colors[colorindex];
 points[i] = c;
 i++;
}
```

We send these colors to the GPU along with their associated vertices in a buffer object. Inside of the buffer object, we'll place the vertex data at the start of the buffer's memory and then follow it with the color data. To do this, however, we’ll need to first allocate a buffer large enough to contain all of the data, and then load data into the buffer in two operations using the OpenGL function glBufferSubData. The function glBufferSubData allows us to update parts of an existing buffer object with new data. The first parameter specifies which array in the buffer we want to update. The second parameter specifies which byte in the buffer to start writing data at, and the third parameter specifies how many bytes to read from the memory pointer, which is passed in using the fourth parameter. Consider the code:

```
GLuint buffer;

glGenBuffers(1, &buffer);
glBindBuffer(GL_ARRAY_BUFFER, buffer);

// Allocate a buffer of uninitialized data of the correct size
glBufferData(GL_ARRAY_BUFFER, sizeof(points) + sizeof(colors),
             NULL, GL_STATIC_DRAW);

// Load the separate arrays of data
glBufferSubData(GL_ARRAY_BUFFER, 0, sizeof(points), points );
glBufferSubData(GL_ARRAY_BUFFER, sizeof(points),
                sizeof(colors), colors );
```

In the above example the first call updates the bytes in the range [0, sizeof(points)-1]. Since we need to write the data for the colors immediately after in the buffer, we start at the byte immediately following the vertex data, which is just the length (in bytes) of the points array, which is sizeof(points). We use that size as the starting offset in the second glBufferSubData call.

If in the shader the color is named vColor, the second vertex array can be set up in the shader initialization:

```
loc2 = glGetAttribLocation(program, "vColor");
glEnableVertexAttribArray(loc2);
glVertexAttribPointer(loc2, 3, GL_FLOAT, GL_FALSE, 0,
                      BUFFER_OFFSET(sizeof(points)));
```

In the vertex shader, we use vColor to set a color to be sent to the fragment shader.

## 2.10.3 Hidden-Surface Removal

If you execute the code in the previous section, you might be confused by the results. The program draws triangles in the order that they are specified in the program. This order is determined by the recursion in our program and not by the geometric relationships among the triangles. Each triangle is drawn (filled) in a solid color and is drawn over those triangles that have already been rendered to the display.
