| GL_ACCUM_BUFFER_BIT | This constant value indicates the accumulation buffer. |
|---|---|

# ## glMatrixMode() Function

This function is used to set the current matrix mode. Following is the general declaration of this function:

```
void glMatrixMode(GLenum Mode);
```

This function takes one parameter Mode that specifies the current matrix mode. The Mode parameter takes one of the following four constant values at a time and set the current matrix mode:

| Constant Value | Description |
|---|---|
| GL_MODELVIEW | This constant value is called model view matrix. |
| GL_PROJECTION | This constant value is called projection matrix that is used to change or convert the geometry. |
| GL_TEXTURE | This constant value is called texture matrix that is used to convert or change the texture coordinates. |
| GL_COLOR | This constant value is called the color matrix that is used to change or convert the color. |

# ## glLoadIdentity() Function

This function is used to replace the current matrix with the identity matrix. An identity matrix is a matrix when we multiply it with any other matrix then it produces the original matrix. The identity matrix does not change other matrix by multiplication. For example, mathematically following is a 3x3 identity matrix:

```
1 0 0
0 1 0
0 0 1
```