each fragment be determined by where the point is located in three dimensions. But we would prefer to use a small number of colors and color the face of each triangle with one of these colors. We can set this scheme by choosing some base colors in the application, such as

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

We send these colors to the GPU along with their associated vertices in a buffer object. Inside of the buffer object, we'll place the vertex data at the start of the buffer's