The glLoadIdentity() function does not take any argument or parameter and does not return any value but it is used to replace the current matrix to the identity matrix. Following is the general declaration of the glLoadIdentity() function:

```
void glLoadIdentity(void);
```

# glOrtho() Function

This function is used to multiply a matrix with an orthographic matrix. Following is the general declaration of this function:

```
void glOrtho(GLdouble left,
GLdouble right,
GLdouble bottom,
GLdouble top,
GLdouble zNear,
GLdouble zFar);
```

This function takes six parameters such as left, right, bottom, top, zNear, and zFar. The left and right parameters specifies the coordinates for the left and right vertical clipping plane, the bottom and top parameters specifies the coordinates for the bottom and top horizontal clipping plane, the zNear parameter specifies the near depth clipping plane, and the zFar parameter specifies the farther depth clipping plane. This function actually creates a box with the left, right, top, bottom, near and far edges.

# The Drawing Section

This is the fifth section or part of the OpenGL program that is used for drawing purposes. This section of the OpenGL program is used to draw the graphics objects. This is the main graphics drawing section or part of the OpenGL program where we draw all the graphics objects. This section or part of the program contains a user-defined callback function that is called or invoked from the main() or driver function of the OpenGL program. The GLUT library provides a function glutDisplayFunc() that is used to call or invoke this user-defined callback function. If we want to draw the graphics objects then we use all the built-in drawing functions and