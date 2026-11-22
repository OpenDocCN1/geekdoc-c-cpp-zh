```
GLfloat position[2];
} vertexStatic;

typedef struct __vertexdynamic
{
    GLubyte color[4];
} VertexDynamic;

// Separate buffers for static and dynamic data.
GLuint  staticBuffer;
GLuint  dynamicBuffer;
GLuint  indexBuffer;

const vertexStatic staticVertexData[] = { ... };
vertexDynamic dynamicVertexData[] = { ... };
const GLubyte indices[] = { ... };

void CreateBuffers()
{
    glGenBuffers(1, &staticBuffer);
    glGenBuffers(1, &dynamicBuffer);
    glGenBuffers(1, &indexBuffer);

    // Static position data
    glBindBuffer(GL_ARRAY_BUFFER, staticBuffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(staticVertexData), staticVertexData,
                 GL_STATIC_DRAW);

    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, indexBuffer);
    glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices,
                 GL_STATIC_DRAW);

    // Dynamic color data
    // While not shown here, the expectation is that the data in this buffer changes
    // between frames.
    glBindBuffer(GL_ARRAY_BUFFER, dynamicBuffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(dynamicVertexData), dynamicVertexData,
                 GL_DYNAMIC_DRAW);
}

void DrawUsingVertexData()
{
    glBindBuffer(GL_ARRAY_BUFFER, staticBuffer);
    glEnableClientState(GL_VERTEX_ARRAY);
    glVertexPointer(2, GL_FLOAT, sizeof(vertexStatic),
                    (void*)offsetof(vertexStatic, position));
    glColorPointer(4, GL_UNSIGNED_BYTE, sizeof(vertexStatic),
                   (void*)offsetof(vertexStatic, color));
    glEnableClientState(GL_COLOR_ARRAY);

    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, indexBuffer);
    glDrawElements(GL_TRIANGLE_STRIP, sizeof(indices)/sizeof(GLubyte),
                   GL_UNSIGNED_BYTE, (void*)0);
}
```