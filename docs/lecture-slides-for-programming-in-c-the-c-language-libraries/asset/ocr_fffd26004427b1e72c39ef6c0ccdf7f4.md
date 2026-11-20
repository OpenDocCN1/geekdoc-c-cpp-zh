# Initialize Vertex Array Object (VAO)

```
void makeVao(GLuint program, GLuint& vao,
GLuint& vbo) {
 static const GLfloat vertices[][3] = {
 {-0.50, -0.50, 0.0},
 { 0.50, -0.50, 0.0},
 { 0.00, 0.50, 0.0}
 };
 glGenVertexArrays(1, &vao);
 glGenBuffers(1, &vbo);
 glBindVertexArray(vao);
 glBindBuffer(GL_ARRAY_BUFFER, vbo);
 glBufferData(GL_ARRAY_BUFFER, sizeof(vertices),
 vertices, GL_STATIC_DRAW);
 GLuint aPosition = glGetAttribLocation(program,
 "aPosition");
 glVertexAttribPointer(aPosition, 3, GL_FLOAT, GL_FALSE,
 0, 0);
 glEnableVertexAttribArray(aPosition);
}
```