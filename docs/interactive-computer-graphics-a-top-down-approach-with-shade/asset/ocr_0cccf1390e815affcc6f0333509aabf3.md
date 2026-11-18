```
void glBufferSubData(GLenum target, GLintptr offset, GLsizeiptr size, const GLvoid *data)
```

updates size bytes starting at offset in the current buffer object with data of type target starting at data.

```
void glVertexAttrib[1234][sfd](GLuint index, TYPE data);
void glVertexAttrib[1234][sfd]v(GLuint index, TYPE *data);
```

specifies values for vertex attributes with the given index.

```
void glVertexAttribPointer(GLuint index, GLint size, GLenum type,
GLboolean normalized, GLsizei stride, const GLvoid* data)
```

points to data where vertex data of size components corresponding to index
are stored. Data are one of the standard types such as GL_INT and GL_FLOAT.
If normalized is set to GL_TRUE, the data will be normalized when stored.
If stride is set to 0, the data are assumed to be contiguous.

```
void glEnableVertexAttribArray(GLuint index)
```

enables the vertex array with identifier index.

```
void glDrawArrays(GLenum mode, GLint first, GLsizei count)
```

creates count elements of the standard OpenGL types mode, such as GL_TRIANGLES
or GL_LINES starting at first.

# D.3 INTERACTION

```
void glutMouseFunc(void *f(int button, int state, int x, int y))
```

registers the mouse callback function f. The callback function returns the button
(GLUT_LEFT_BUTTON, GLUT_MIDDLE_BUTTON, GLUT_RIGHT_BUTTON), the state
of the button after the event (GLUT_UP, GLUT_DOWN), and the position of the mouse
relative to the top-left corner of the window.