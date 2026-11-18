![](bbox=[0.315, 0.115, 0.93, 0.225])

# FIGURE 2.4 Library organization.

windowing system.2 We introduce a few of its functions in this chapter and describe more of them in Chapter 3.

Figure 2.4 shows the organization of the libraries for an X Window System environment. For this window system, GLUT will use GLX and the X libraries. The application program, however, can use only GLUT functions and thus can be recompiled with the GLUT library for other window systems.

OpenGL makes heavy use of defined constants to increase code readability and avoid the use of magic numbers. Thus, strings such as GL_FILL and GL_POINTS are defined in header (.h) files. In most implementations, one of the include lines

```
#include <GL/glut.h>
```

or

```
#include <GLUT/glut.h>
```

is sufficient to read in glut.h and gl.h.

Although OpenGL is not object oriented, it supports a variety of data types through multiple forms for many functions. For example, we will use various forms of the function glUniform to transfer data to shaders. If we transfer a floating-point number such as a time value, we would use glUniform1f. We could use glUniform3fv to transfer an integer position in three dimensions through a pointer to a three-dimensional array of ints. Later, we will use the form glUniformMatrix4fv to transfer a 4 x 4 matrix of floats. We will refer to such functions using the notation

```
glSomeFunction*();
```

where the * can be interpreted as either two or three characters of the form nt or ntv, where n signifies the number of dimensions (2, 3, 4, or matrix); t denotes the data type, such as integer (i), float (f), or double (d); and v, if present, indicates that the variables are specified through a pointer to an array, rather than through an argument