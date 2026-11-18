we created by bisection to the unit sphere by normalizing each bisected vertex, using the normalization function normalize in vec.h. We can now subdivide a single triangle, defined by the vertices a, b, and c:

```
point4 v1, v2, v3;
v1 = normalize(a + b);
v2 = normalize(a + c);
v3 = normalize(b + c);

triangle(a, v2, v1);
triangle(c, v3, v2);
triangle(b, v1, v3);
triangle(v1, v2, v3);
```

We can use this code in our tetrahedron routine to generate 16 triangles rather than 4, but we would rather be able to repeat the subdivision process n times to generate successively closer approximations to the sphere. By calling the subdivision routine recursively, we can control the number of subdivisions.

First, we make the tetrahedron routine depend on the depth of recursion by adding an argument n:

```
void tetrahedron(int n)
{
    divide_triangle(v[0], v[1], v[2], n);
    divide_triangle(v[3], v[2], v[1], n);
    divide_triangle(v[0], v[3], v[1], n);
    divide_triangle(v[0], v[2], v[3], n);
}
```

The divide_triangle function calls itself to subdivide further if n is greater than zero but generates triangles if n has been reduced to zero. Here is the code:

```
void divide_triangle(point4 a, point4 b, point4 c, int n)
{
    point4 v1, v2, v3;
    if (n>0)
    {
        v1 = normalize(v[a] + v[b]);
        v2 = normalize(v[a] + v[c]);
        v3 = normalize(v[b] + v[c]);
        divide_triangle(a, v2, v1, n-1);
        divide_triangle(c, v3, v2, n-1);
        divide_triangle(b, v1, v3, n-1);
        divide_triangle(v1, v2, v3, n-1);
    }
    else triangle(a, b, c);
}
```