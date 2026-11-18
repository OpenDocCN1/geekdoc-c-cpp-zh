

![](img/35e619ad054ed9864569136343c33f02_273_0.png)

图 4.43 高度场。

the function f is known only discretely, and we have a set of samples or measurements of experimental data of the form

$y_{ij} = f(x_i, z_j)$.

We assume that these data points are equally spaced such that

$x_i = x_0 + i \Delta x, \quad i = 0, \dots, N,$ $z_j = z_0 + j \Delta z, \quad j = 0, \dots, M,$

where $\Delta x$ and $\Delta z$ are the spacing between the samples in the x- and z-directions, respectively. If f is known analytically, then we can sample it to obtain a set of discrete data with which to work.

Probably the simplest way to display the data is to draw a line strip for each value of x and another for each value of z, thus generating N + M line strips. Suppose that the height data are in an array data. We can form a single array with the data converted to vertices arranged in rows with the code

```
float data[N][M];
point4 vertices[2*N*M];

int k = 0;
for(int i = 0; i<N; i++) for(int j=0; j<M; j++)
{
    vertices[k] = vec4(i, data[i][j], j, 1.0);
    k++;
}
```

We can form an array for the vertices by column by switching roles of i and j as follows:

```
point4 vertices[N*M];

int k = 0;
for(int i = 0; i<N; i++) for(int j=0; j<M; j++)
{
    vertices[k] = point4(j, data[j][i], i, 1.0);
    k++;
}
```

We usually will want to scale the data to be over a convenient range, such as (0, 1), and scale the x and z values to make them easier to display as part of the model-view matrix or, equivalently, by adjusting the size of the view volume.

We can display these vertices by sending both arrays to the vertex shader. So in the initialization set up the vertex buffer object with the correct size but without sending any data:

```
GLuint buffer;

glBindVertexArray(buffer);

loc = glGetAttribLocation(program, "vPosition");
glEnableVertexAttribArray(loc);
glVertexAttribPointer(loc, 4, GL_FLOAT, GL_FALSE, 0,
                      BUFFER_OFFSET(0));

glGenBuffers(1, &buffer);
glBindBuffer(GL_ARRAY_BUFFER, buffer);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), NULL,
             GL_DYNAMIC_DRAW);
```

In the display callback, we load the two vertex arrays successively and display them:

```
/* form array of vertices by row here */
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices,
             GL_DYNAMIC_DRAW);
glDrawArrays(GL_LINE_STRIP, 0, N*M);

/* form array of vertices by column here */
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices,
             GL_DYNAMIC_DRAW);
glDrawArrays(GL_LINE_STRIP, 0, N*M);
```

You should now be able to complete a program to display the data. Figure 4.44 shows a rectangular mesh from height data for a part of Honolulu, Hawaii. These data are available on the Web site for the book. There are a few problems with this simple approach.

![](img/35e619ad054ed9864569136343c33f02_275_0.png)

图 4.44 使用线条带绘制的檀香山数据网格图。

One is that we have to load data onto the GPU twice every time we want to display the mesh and thus are wasting a lot of time moving data from the CPU to the GPU. A second problem is that we are not doing any hidden-surface removal, so we see the lines from parts of the original surface that should be hidden from the viewer. Third, there are some annoying “extra” lines that appear from the end of one row (or column) to the next row (or column). These lines are a consequence of putting all rows (and columns) into a single line strip.

We can get around the last problem by assigning vertex colors carefully. The first two problems can be avoided by displaying the data as a surface using polygons. An added advantage in using polygons is that we will be able to extend our code to displaying the mesh with lights and material properties in Chapter 5.

## 4.9.1 将网格显示为表面

One simple way to generate a surface is through a triangular mesh. We can use the four points $y_{i,j}$, $y_{i+1,j}$, $y_{i,j+1}$, and $y_{i+1,j+1}$ to generate two triangles. Thus, the height data specify a mesh of 2NM triangles.

The basic OpenGL program is straightforward. We can form the array of triangle data in the main function or as part of initialization as in the following code, which normalizes the data to be in the range (0, 1), the x values to be over (-1, 1), and the z values to be over (-1, 0):

```
float data[N][M]; // all values assumed non negative
float fmax; // maximum of data
point4 triangles[6*N*M]; // vertex positions
float fn = (float)N;
float fm = (float)M;

int k =0;
for(i=0; i<N-1; i++) for(j=0; j<M-1;j++)
//NM quads, 2 triangles/quad
{
 triangles[k] = vec4(2.0*(i/fn-0.5), data[i][j]/fmax, -j/fm,
 1.0); k++;
 triangles[k] = vec4(2.0*((i+1)/fn-0.5), data[i+1][j]/fmax,
 -j/fm, 1.0); k++;
 triangles[k] = vec4(2.0*(i/fn-0.5), data[i+1][j+1]/fmax,
 -(j+1)/fm, 1.0); k++;
 triangles[k] = vec4(2.0*((i+1)/fn-0.5), data[i+1][j+1]/fmax,
 -(j+1)/fm, 1.0); k++;
 triangles[k] = vec4(2.0*(i/fn-0.5), data[i+1][j]/fmax,
 -j/fm, 1.0); k++;
 triangles[k] = vec4(2.0*((i+1)/fn-0.5), data[i+1][j+1]/fmax,
 -(j+1)/fm, 1.0); k++;
 triangles[k] = vec4(2.0*(i/fn-0.5), data[i][j+1]/fmax,
 -(j+1)/fm, 1.0); k++;
}
```

We initialize the vertex array as before,

```
glBindVertexArray(buffer);

loc = glGetAttribLocation(program, "vPosition");
glEnableVertexAttribArray(loc);
glVertexAttribPointer(loc, 4, GL_FLOAT, GL_FALSE, 0,
 BUFFER_OFFSET(0));

glGenBuffers(1, buffers);
glBindBuffer(GL_ARRAY_BUFFER, buffers[0]);
glBufferData(GL_ARRAY_BUFFER, sizeof(triangles), triangles,
 GL_STATIC_DRAW);
```

and display it as

```
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE);
glDrawArrays(GL_TRIANGLES, 0, 6*N*M);
```

If we integrate this code with our previous example using line strips, the output will look almost identical. Although we have designed a surface, by choosing to display only the edges by using a polygon mode of GL_LINE, we do not generate any fragments corresponding to the inside of the polygon, and thus we see the edges of polygons that would be hidden if the mode were GL_FILL. We can fix this problem by rendering the data twice, first as a filled white surface and second as black lines. Because the data are already on the GPU, we do not have to send any vertex data to the GPU for the second rendering. We can specify two colors in the initialization that we will send to the fragment shader

```
color4 white = vec4(1.0, 1.0, 1.0, 1.0);
color4 black = vec4(0.0, 0.0, 0.0, 1.0);

color_loc = glGetUniformLocation(program, "fcolor");
```

and then modify to the display callback to have the code

```
glPolygonMode(GL_FRONT_AND_BACK, GL_FILL);
glUniform4fv(color_loc, 1, white);
glDrawArrays(GL_TRIANGLES, 0, 6*N*M);
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE);
glUniform4fv(color_loc, 1, black);
glDrawArrays(GL_TRIANGLES, 0, 6*N*M);
```

The modified fragment shader is

```
uniform vec4 fcolor;
void main()
{
    gl_FragColor = fcolor;
}
```

## 4.9.2 多边形偏移

There are interesting aspects to this OpenGL program, and we can make various modifications. First, if we use all the data, the resulting plot may contain many small polygons. The resulting density of lines in the display may be annoying and can contain moiré patterns. Hence, we might prefer to subsample the data either by using every kth point for some k or by averaging groups of data points to obtain a new set of samples with smaller N and M.

There is one additional trick that we used in the display of Figure 4.44. If we draw both a polygon and a line loop with the code in the previous section, then each triangle is rendered twice in the same plane, once filled and once by its edges. Even though the second rendering of just the edges is done with filled rendering, numerical inaccuracies in the renderer often cause parts of second rendering to lie behind the corresponding fragments in the first rendering. We can avoid this problem by enabling the **polygon offset mode** and setting the offset parameters using `glPolygonOffset`. Polygon fill offset moves fragments slightly away from the viewer, so all the desired lines should be visible. In initialization, we can set up polygon offset by

```
glEnable(GL_POLYGON_OFFSET_FILL);
glPolygonOffset(1.0, 1.0);
```

The two parameters in Polygon Offset are combined with the slope of the polygon and an implementation-dependent constant. Consequently, you may have to do a little experimentation to find the best values.

Perhaps the greatest weakness of our code is that we are sending too much data to the GPU and not using the most efficient rendering method. Consider a mesh consisting of a single row of N quadrilaterals. If we render it as 2N triangles using

