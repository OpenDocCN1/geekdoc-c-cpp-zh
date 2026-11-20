+   - header files for OpenGL located in GL (or OpenGL) directory
+   - definitions necessary for OpenGL can be found in header file gl.h
+   - above header file provides definitions of all constants and data types (e.g., GLint and GLfloat) and function declarations for OpenGL
+   - on some platforms, in order to access newer OpenGL functionality, may need to include glew.h (typically in GL directory) before gl.h
+   - normally, OpenGL used in conjunction with another helper library such as GLFW or GLUT
+   - other helper libraries also have header files of their own that must be included
+   - often header files for helper libraries include gl.h