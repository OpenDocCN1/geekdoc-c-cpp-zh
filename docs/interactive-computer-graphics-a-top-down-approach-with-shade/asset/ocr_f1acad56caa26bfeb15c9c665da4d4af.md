```
GLuint abuffer, buffer;
glGenVertexArrays(1, &abuffer);
glBindVertexArray(abuffer);

int loc = glGetAttribLocation(program, "vPosition");
glEnableVertexAttribArray(loc);
glVertexAttribPointer(loc, 4, GL_FLOAT, GL_FALSE, 0,
                    BUFFER_OFFSET(0));
color_loc = glGetUniformLocation(program, "vColor");

glGenBuffers(1, &abuffer);
glBindBuffer(GL_ARRAY_BUFFER, buffer);
glBufferData(GL_ARRAY_BUFFER, sizeof(square), square,
             GL_STATIC_DRAW);
```

If the data do not change, we can also set the projection matrix and model-view matrix as part of initialization and send them to the vertex shader:

```
model_view = LookAt(eye, at, up);
projection = Ortho(left, right, bottom, top, near, far);
glUniformMatrix4fv(model_loc, 1, GL_TRUE, model_view);
glUniformMatrix4fv(projection_loc, 1, GL_TRUE, projection);
```

The core of the display callback is

```
void display()
{
    mat4 mm;
    // clear the window
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

    // render red square
    glUniform4fv(color_loc, 1, red);
    glDrawArrays(GL_TRIANGLE_STRIP, 0, 4);

    // matrix to compute vertices of shadow polygon
    mm = model_view*Translate(light[0], light[1],
             light[2])*mm*Translate(-light[0], -light[1], -light[2]);
    glUniformMatrix4fv(matrix_loc, 1, GL_TRUE, mm);

    // render shadow polygon
    glUniform4fv(color_loc, 1, black);
    glDrawArrays(GL_TRIANGLE_STRIP, 0, 4);
    glutSwapBuffers();
}
```