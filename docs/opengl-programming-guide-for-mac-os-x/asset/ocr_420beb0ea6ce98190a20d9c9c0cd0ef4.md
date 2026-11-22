# Figure 9-2 Vertex data path

![](bbox=[0.176, 0.123, 0.696, 0.346])

Figure 9-3 takes a closer look at the vertex data path when using immediate mode. Without any optimizations, your vertex data may be copied at various points in the data path. If your application uses immediate mode to each vertex separately, calls to OpenGL first modify the current vertex, which is copied into the command buffer whenever your application makes a glVertex* call. This is not only expensive in terms of copy operations, but also in function overhead to specify each vertex.

# Figure 9-3 Immediate mode requires a copy of the current vertex data

![](bbox=[0.176, 0.493, 0.476, 0.706])

The OpenGL commands glDrawRangeElements, glDrawElements, and glDrawArrays render multiple geometric primitives from array data, using very few subroutine calls. Listing 9-1 shows a typical implementation. Your application creates a vertex structure that holds all the elements for each vertex. For each element, you enable a client array and provide a pointer and offset to OpenGL so that it knows how to find those elements.

# Listing 9-1 Submitting vertex data using glDrawElements.

```
```c
typedef struct _vertexStruct
{
    GLfloat position[2];
    GLubyte color[4];
};
```
```