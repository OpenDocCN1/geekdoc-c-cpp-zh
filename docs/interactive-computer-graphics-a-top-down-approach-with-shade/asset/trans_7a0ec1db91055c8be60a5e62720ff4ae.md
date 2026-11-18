

```cpp
glGenBuffers( 1, &buffer );
glBindBuffer( GL_ARRAY_BUFFER, buffer );
glBufferData( GL_ARRAY_BUFFER,
    sizeof(points) + sizeof(quad_colors) +
    sizeof(tex_coords), NULL, GL_STATIC_DRAW );
// Specify an offset to keep track of where we're placing data in
// our vertex array buffer.  We'll use the same technique when we
// associate the offsets with vertex attribute pointers.
GLintptr offset = 0;
glBufferSubData( GL_ARRAY_BUFFER, offset, sizeof(points), points );
offset += sizeof(points);
glBufferSubData( GL_ARRAY_BUFFER, offset,
    sizeof(quad_colors), quad_colors );
offset += sizeof(quad_colors);
glBufferSubData( GL_ARRAY_BUFFER, offset, sizeof(tex_coords),
    tex_coords );
// Load shaders and use the resulting shader program
GLuint program = InitShader( "vshader71.glsl", "fshader71.glsl" );
glUseProgram( program );
// set up vertex arrays
offset = 0;
GLuint vPosition = glGetAttribLocation( program, "vPosition" );
glEnableVertexAttribArray( vPosition );
glVertexAttribPointer( vPosition, 4, GL_FLOAT, GL_FALSE, 0,
    BUFFER_OFFSET(offset) );
offset += sizeof(points);
GLuint vColor = glGetAttribLocation( program, "vColor" );
glEnableVertexAttribArray( vColor );
glVertexAttribPointer( vColor, 4, GL_FLOAT, GL_FALSE, 0,
    BUFFER_OFFSET(offset) );
offset += sizeof(quad_colors);
GLuint vTexCoord = glGetAttribLocation( program, "vTexCoord" );
glEnableVertexAttribArray( vTexCoord );
glVertexAttribPointer( vTexCoord, 2, GL_FLOAT, GL_FALSE, 0,
    BUFFER_OFFSET(offset) );
// Set the value of the fragment shader texture sampler variable
// ("texture") to the appropriate texture unit. In this case,
// zero, for GL_TEXTURE0 which was previously set by calling
// glActiveTexture( void ).
glUniform1i( glGetUniformLocation( program, "texture" ), 0 );
```

theta = glGetUniformLocation( program, "theta" );

glEnable( GL_DEPTH_TEST );

glClearColor( 1.0, 1.0, 1.0, 1.0 );
}

```cpp
void display( void )
{
glClear( GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT );
	glUniform3fv( theta, 1, Theta );
	glDrawArrays( GL_TRIANGLES, 0, NumVertices );
	glutSwapBuffers();
}
```

```cpp
void mouse( int button, int state, int x, int y )
{
if ( state == GLUT_DOWN ) {
	switch ( button ) {
	case GLUT_LEFT_BUTTON: Axis = Xaxis; break;
	case GLUT_MIDDLE_BUTTON: Axis = Yaxis; break;
	case GLUT_RIGHT_BUTTON: Axis = Zaxis; break;
	}
}
}
```

```cpp
void idle( void )
{
Theta[Axis] += 0.01;

if ( Theta[Axis] > 360.0 ) {
Theta[Axis] -= 360.0;
}
	glutPostRedisplay();
}
```

```cpp
void keyboard( unsigned char key, int mousex, int mousey )
{
switch ( key ) {
 case 033: // Escape Key
 case 'q': case 'Q':
 exit( EXIT_SUCCESS );
 break;
 case '1':
 glBindTexture( GL_TEXTURE_2D, textures[0] );
 break;
 case '2':
 glBindTexture( GL_TEXTURE_2D, textures[1] );
 break;
 }
 glutPostRedisplay();
}
```

```cpp
int
main( int argc, char **argv )
{
 glutInit( &argc, argv );
 glutInitDisplayMode( GLUT_RGBA | GLUT_DOUBLE | GLUT_DEPTH );
 glutInitWindowSize( 512, 512 );
 glutInitContextVersion( 3, 2 );
 glutInitContextProfile( GLUT_CORE_PROFILE );
 glutCreateWindow( "Color Cube" );
 glewInit();
 init();
 glutDisplayFunc( display );
 glutKeyboardFunc( keyboard );
 glutMouseFunc( mouse );
 glutIdleFunc( idle );
 glutMainLoop();
 return 0;
}
```

### A.8.2 顶点着色器

```glsl
#version 150
in vec4 vPosition;
in vec4 vColor;
in vec2 vTexCoord;
```

```glsl
out vec4 color;
out vec2 texCoord;

uniform vec3 theta;

void main()
{
    const float DegreesToRadians = 3.14159265 / 180.0;

    vec3 c = cos( DegreesToRadians * theta );
    vec3 s = sin( DegreesToRadians * theta );

    mat4 rx = mat4( 1.0, 0.0, 0.0, 0.0,
                    0.0, c.x, -s.x, 0.0,
                    0.0, s.x, c.x, 0.0,
                    0.0, 0.0, 0.0, 1.0 );

    mat4 ry = mat4( c.y, 0.0, s.y, 0.0,
                    0.0, 1.0, 0.0, 0.0,
                   -s.y, 0.0, c.y, 0.0,
                    0.0, 0.0, 0.0, 1.0 );

    mat4 rz = mat4( c.z, -s.z, 0.0, 0.0,
                    s.z, c.z, 0.0, 0.0,
                    0.0, 0.0, 0.0, 0.0,
                    0.0, 0.0, 0.0, 1.0 );

    color = vColor;
    texCoord = vTexCoord;
    gl_Position = rz * ry * rx * vPosition;
}
```

### A.8.3 片元着色器

```glsl
#version 150

in vec4 color;
in vec2 texCoord;

out vec4 fColor;

uniform sampler2D texture;

void main()
{
    fColor = color * texture2D( texture, texCoord );
}
```

## A.9 带树遍历的图形

### A.9.1 应用程序代码

```cpp
#include "Angel.h"
#include <assert.h>

typedef Angel::vec4 point4;
typedef Angel::vec4 color4;

const int NumVertices = 36; //(6 faces)(2 triangles/face)
                              // (3 vertices/triangle)

point4 points[NumVertices];
color4 colors[NumVertices];

point4 vertices[8] = {
    point4( -0.5, -0.5,  0.5, 1.0 ),
    point4( -0.5,  0.5,  0.5, 1.0 ),
    point4(  0.5,  0.5,  0.5, 1.0 ),
    point4(  0.5, -0.5,  0.5, 1.0 ),
    point4( -0.5, -0.5, -0.5, 1.0 ),
    point4( -0.5,  0.5, -0.5, 1.0 ),
    point4(  0.5,  0.5, -0.5, 1.0 ),
    point4(  0.5, -0.5, -0.5, 1.0 )
};
```

```cpp
// RGBA colors
color4 vertex_colors[8] = {
    color4( 0.0, 0.0, 0.0, 1.0 ),  // black
    color4( 1.0, 0.0, 0.0, 1.0 ),  // red
    color4( 1.0, 1.0, 0.0, 1.0 ),  // yellow
    color4( 0.0, 1.0, 0.0, 1.0 ),  // green
    color4( 0.0, 0.0, 1.0, 1.0 ),  // blue
    color4( 1.0, 0.0, 1.0, 1.0 ),  // magenta
    color4( 1.0, 1.0, 1.0, 1.0 ),  // white
    color4( 0.0, 1.0, 1.0, 1.0 )   // cyan
};
```

```cpp
///////////////////////////////////////////////////////////
```

```cpp
class MatrixStack {
    int   _index;
    int   _size;
    mat4* _matrices;

public:
    MatrixStack( int numMatrices = 32 ):_index(0), _size(numMatrices)
```

```cpp
{ _matrices = new mat4[numMatrices]; }

~MatrixStack( void )
{
    delete[] _matrices;
}

mat4& push( const mat4& m ) {
    assert( _index + 1 < _size );
    _matrices[_index++] = m;
}

mat4 pop( void ) {
    assert( _index - 1 >= 0 );
    _index--;
    return _matrices[_index + 1];

};
```

```cpp
MatrixStack mvstack;
mat4 model_view;
GLuint ModelView, Projection;
```

//////////////////////////////////////////

```cpp
#define TORSO_HEIGHT 5.0
#define TORSO_WIDTH 1.0
#define UPPER_ARM_HEIGHT 3.0
#define LOWER_ARM_HEIGHT 2.0
#define UPPER_LEG_WIDTH 0.5
#define LOWER_LEG_WIDTH 0.5
#define LOWER_LEG_HEIGHT 2.0
#define UPPER_LEG_HEIGHT 3.0
#define UPPER_LEG_WIDTH 0.5
#define UPPER_ARM_WIDTH 0.5
#define LOWER_ARM_WIDTH 0.5
#define HEAD_HEIGHT 1.5
#define HEAD_WIDTH 1.0
```

```cpp
// Set up menu item indices, which we can also use with the joint angles
enum {
    Torso = 0,
    Head = 1,
    Head1 = 1,
    Head2 = 2,
    LeftUpperArm = 3,
    LeftLowerArm = 4,
    RightUpperArm = 5,
    RightLowerArm = 6,
    LeftUpperleg = 7,
```

```cpp
    LeftLowerLeg = 8,
    RightUpperLeg = 9,
    RightLowerLeg = 10,
    NumNodes,
    Quit
};
```

```cpp
// Joint angles with initial values
GLfloat theta[NumNodes] = {
    0.0, // Torso
    0.0, // Head1
    0.0, // Head2
    0.0, // LeftUpperArm
    0.0, // LeftLowerArm
    0.0, // RightUpperArm
    0.0, // RightLowerArm
    180.0, // LeftUpperLeg
    0.0, // LeftLowerLeg
    180.0, // RightUpperLeg
    0.0 // RightLowerLeg
};
```

```cpp
GLint angle = Head2;
```

```cpp
//--------------------------------------------------------------
```

```cpp
struct Node {
    mat4 transform;
    void (*render)( void );
    Node* sibling;
    Node* child;

    Node( void ) : render(NULL), sibling(NULL), child(NULL) {}

    Node( mat4& m, void (*render)( void ), Node* sibling, Node* child ) :
        transform(m), render(render), sibling(sibling), child(child) {}
};
```

```cpp
Node nodes[NumNodes];
```

```cpp
//--------------------------------------------------------------
```

```cpp
int Index = 0;
```

```cpp
void quad( int a, int b, int c, int d )
{
    colors[Index] = vertex_colors[a]; points[Index] = vertices[a]; Index++;
    colors[Index] = vertex_colors[a]; points[Index] = vertices[b]; Index++;
    colors[Index] = vertex_colors[a]; points[Index] = vertices[c]; Index++;
    colors[Index] = vertex_colors[a]; points[Index] = vertices[a]; Index++;
    colors[Index] = vertex_colors[a]; points[Index] = vertices[c]; Index++;
    colors[Index] = vertex_colors[a]; points[Index] = vertices[d]; Index++;
}
```

```cpp
void
colorcube( void )
{
    quad( 1, 0, 3, 2 );
    quad( 2, 3, 7, 6 );
    quad( 3, 0, 4, 7 );
    quad( 6, 5, 1, 2 );
    quad( 4, 5, 6, 7 );
    quad( 5, 4, 0, 1 );
}
```

```cpp
//------------------------------------------------------------
void
traverse( Node* node )
{
    if ( node == NULL ) { return; }

    mvstack.push( model_view );

    model_view *= node->transform;
    node->render();

    if ( node->child ) { traverse( node->child ); }

    model_view = mvstack.pop();

    if ( node->sibling ) { traverse( node->sibling ); }
}
```

```cpp
//------------------------------------------------------------
void
torso( void )
{
    mvstack.push( model_view );

    mat4 instance = ( Translate( 0.0, 0.5 * TORSO_HEIGHT, 0.0 ) *
                      Scale( TORSO_WIDTH, TORSO_HEIGHT, TORSO_WIDTH ) );
}
```

