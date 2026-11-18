```
uniform float time;
attribute vec4 vPosition;

void main()
{
    vPosition.x *= (1+sin(time));
    gl_Position = vPosition;
}
```

We still must establish a connection between the corresponding time variables in the application and the shader and get the values from the application to the shader.

After the shaders have been compiled and linked, we can get the correspondence in the application in a manner similar to vertex attributes. We get the location by

```
GLint timeParam;
```

```
timeParam = glGetUniformLocation(program, "time");
```

Now whenever we want to send the elapsed time to the shader, we execute

```
glUniform1f(timeParam, etime);
```

There are forms of glUniform corresponding to all the types supported by GLSL, including floats, ints, and two-, three-, and four-dimensional vectors and matrices.

For the 4 x 4 rotation matrix, we use the form

```
glUniformMatrix4fv(matrix_loc, 1, GL_TRUE, ctm);
```

Here, matrix_loc is determined by

```
GLint matrix_loc;
```

```
matrix_loc = getUniformLocation(program, "rotation");
```

for the vertex shader

```
in vec4 vPosition;
in vec4 vColor;
out vec4 color;
uniform mat4 rotation;
```

```
void main()
{
    gl_Position = rotation*vPosition;
    color = vColor;
}
```