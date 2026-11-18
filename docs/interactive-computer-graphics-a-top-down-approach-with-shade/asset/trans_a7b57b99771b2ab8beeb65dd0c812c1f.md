

```c
{
colorcube( void );

// Initialize tree
initModes( void );

// Create a vertex array object
GLuint vao;
glGenVertexArrays( 1, &vao );
glBindVertexArray( vao );

// Create and initialize a buffer object
GLuint buffer;
glGenBuffers( 1, &buffer );
glBindBuffer( GL_ARRAY_BUFFER, buffer );
glBufferData( GL_ARRAY_BUFFER, sizeof(points) + sizeof(colors),
NULL, GL_DYNAMIC_DRAW );
glBufferSubData( GL_ARRAY_BUFFER, 0, sizeof(points), points );
glBufferSubData( GL_ARRAY_BUFFER, sizeof(points), sizeof(colors),
colors );

// Load shaders and use the resulting shader program
GLuint program = InitShader( "vshader83.glsl", "fshader83.glsl" );
glUseProgram( program );

GLuint vPosition = glGetAttribLocation( program, "vPosition" );
glEnableVertexAttribArray( vPosition );
glVertexAttribPointer( vPosition, 4, GL_FLOAT, GL_FALSE, 0,
BUFFER_OFFSET(0) );

GLuint vColor = glGetAttribLocation( program, "vColor" );
glEnableVertexAttribArray( vColor );
glVertexAttribPointer( vColor, 4, GL_FLOAT, GL_FALSE, 0,
BUFFER_OFFSET(points) );

ModelView = glGetUniformLocation( program, "ModelView" );
Projection = glGetUniformLocation( program, "Projection" );

glEnable( GL_DEPTH_TEST );
glPolygonMode( GL_FRONT_AND_BACK, GL_LINE );

glClearColor( 1.0, 1.0, 1.0, 1.0 );
}
```

```c
//--------------------------------------------------------------
void
keyboard( unsigned char key, int x, int y )
{
    switch( key ) {
        case 033: // Escape Key
        case 'q': case 'Q':
            exit( EXIT_SUCCESS );
            break;
    }
}

//--------------------------------------------------

int
main( int argc, char **argv )
{
    glutInit( &argc, argv );
    glutInitDisplayMode( GLUT_DOUBLE | GLUT_RGB | GLUT_DEPTH );
    glutInitWindowSize( 512, 512 );
    glutInitContextVersion( 3, 2 );
    glutInitContextProfile( GLUT_CORE_PROFILE );
    glutCreateWindow( "robot" );

    glewInit( void );

    init( void );

    glutDisplayFunc( display );
    glutReshapeFunc( reshape );
    glutKeyboardFunc( keyboard );
    glutMouseFunc( mouse );

    glutCreateMenu( menu );
    glutAddMenuEntry( "torso", Torso );
    glutAddMenuEntry( "head1", Head1 );
    glutAddMenuEntry( "head2", Head2 );
    glutAddMenuEntry( "right_upper_arm", RightUpperArm );
    glutAddMenuEntry( "right_lower_arm", RightLowerArm );
    glutAddMenuEntry( "left_upper_arm", LeftUpperArm );
    glutAddMenuEntry( "left_lower_arm", LeftLowerArm );
    glutAddMenuEntry( "right_upper_leg", RightUpperLeg );
    glutAddMenuEntry( "right_lower_leg", RightLowerLeg );
    glutAddMenuEntry( "left_upper_leg", LeftUpperLeg );
    glutAddMenuEntry( "left_lower_leg", LeftLowerLeg );
    glutAddMenuEntry( "quit", Quit );
    glutAttachMenu( GLUT_MIDDLE_BUTTON );

    glutMainLoop( void );

    return 0;
}
```

## A.9.2 顶点着色器

```c
#version 150
in vec4 vPosition;
in vec4 vColor;
out vec4 color;
uniform mat4 ModelView;
uniform mat4 Projection;
void main()
{
    color = vColor;
    gl_Position = Projection*ModelView*vPosition;
}
```

## A.9.3 片元着色器

```c
#version 150
in vec4 color;
out vec4 fColor;
void main()
{
    fColor = color;
}
```

## A.10 茶壶渲染器

### A.10.1 应用程序代码

```c
#include "Angel.h"
typedef Angel::vec4 point4;
// Define a convenient type for referencing patch control points, which
// is used in the declaration of the vertices' array (used in "vertices.h")
typedef GLfloat point3[3];
#include "vertices.h"
#include "patches.h"
const int NumTimesToSubdivide = 3;
const int PatchesPerSubdivision = 4;
const int NumQuadsPerPatch =
    (int) pow( PatchesPerSubdivision, NumTimesToSubdivide );
const int NumTriangles =
    NumTeapotPatches * NumQuadsPerPatch * 2; // triangles / quad
const int NumVertices =
    NumTriangles * 3; // vertices / triangle

int Index = 0;
point4 points[NumVertices];

GLuint Projection;

enum { X = 0, Y = 1, Z = 2 };

//-------------------------------------------

void
divide_curve( point4 c[4], point4 r[4], point4 l[4] )
{
// Subdivide a Bezier curve into two equivalent Bezier curves:
// left (l) and right (r) sharing the midpoint of the middle
// control point
point4 t, mid = ( c[1] + c[2] ) / 2;

l[0] = c[0];
l[1] = ( c[0] + c[1] ) / 2;
l[2] = ( l[1] + mid ) / 2;

r[3] = c[3];
r[2] = ( c[2] + c[3] ) / 2;
r[1] = ( mid + r[2] ) / 2;

l[3] = r[0] = ( l[2] + r[1] ) / 2;

for ( int i = 0; i < 4; ++i ) {
    l[i].w = 1.0;
    r[i].w = 1.0;
}
}

//-------------------------------------------

void
draw_patch( point4 p[4][4] )
{
// Draw the quad (as two triangles) bounded by the corners of the
// Bezier patch.
points[Index++] = p[0][0];
points[Index++] = p[3][0];
points[Index++] = p[3][3];
points[Index++] = p[0][0];
points[Index++] = p[3][3];
points[Index++] = p[3][3];
points[Index++] = p[0][3];
}
//////////////

inline void
transpose( point4 a[4][4] )
{
    for ( int i = 0; i < 4; i++ ) {
        for ( int j = i; j < 4; j++ ) {
            point4 t = a[i][j];
            a[i][j] = a[j][i];
            a[j][i] = t;
        }
    }
}

void
divide_patch( point4 p[4][4], int count )
{
    if ( count > 0 ) {
        point4 q[4][4], r[4][4], s[4][4], t[4][4];
        point4 a[4][4], b[4][4];

        // subdivide curves in u direction, transpose results, divide
        // in u direction again (equivalent to subdivision in v)
        for ( int k = 0; k < 4; ++k ) {
            divide_curve( p[k], a[k], b[k] );
        }

        transpose( a );
        transpose( b );

        for ( int k = 0; k < 4; ++k ) {
            divide_curve( a[k], q[k], r[k] );
            divide_curve( b[k], s[k], t[k] );
        }

        // recursive division of 4 resulting patches
        divide_patch( q, count - 1 );
        divide_patch( r, count - 1 );
        divide_patch( s, count - 1 );
        divide_patch( t, count - 1 );
    } else {
        draw_patch( p );
    }
}
```

```c
//--------------------------------------------------------------
void
init( void )
{
    for ( int n = 0; n < NumTeapotPatches; n++ ) {
        point4  p[4][4];
    // Initialize each patch's control point data
    for ( int i = 0; i < 4; ++i ) {
        for ( int j = 0; j < 4; ++j ) {
            point3& v = vertices[indices[n][i][j]];
            p[i][j] = point4( v[X], v[Y], v[Z], 1.0 );
        }
    }
    // Subdivide the patch
        divide_patch( p, NumTimesToSubdivide );
    }
    // Create a vertex array object
    GLuint  vao;
    glGenVertexArrays( 1, &vao );
    glBindVertexArray( vao );
    // Create and initialize a buffer object
    GLuint  buffer;
    glGenBuffers( 1, &buffer );
    glBindBuffer( GL_ARRAY_BUFFER, buffer );
    glBufferData( GL_ARRAY_BUFFER, sizeof(points), points,
                  GL_STATIC_DRAW );
    // Load shaders and use the resulting shader program
    GLuint  program = InitShader( "vshader01.glsl", "fshader01.glsl" );
    glUseProgram( program );
    // set up vertex arrays
    GLuint  vPosition = glGetAttribLocation( program, "vPosition" );
    glEnableVertexAttribArray( vPosition );
    glVertexAttribPointer( vPosition, 4, GL_FLOAT, GL_FALSE, 0,
                           BUFFER_OFFSET(0) );
    Projection = glGetUniformLocation( program, "Projection" );
    glPolygonMode( GL_FRONT_AND_BACK, GL_LINE );
    glClearColor( 1.0, 1.0, 1.0, 1.0 );
}
```

```c
void
display( void )
{
    glClear( GL_COLOR_BUFFER_BIT );
    glDrawArrays( GL_TRIANGLES, 0, NumVertices );
    glutSwapBuffers( void );
}
```

```c
void
reshape( int width, int height )
{
    glViewport( 0, 0, width, height );

    GLfloat left = -4.0, right = 4.0;
    GLfloat bottom = -3.0, top = 5.0;
    GLfloat zNear = -10.0, zFar = 10.0;

    GLfloat aspect = GLfloat(width)/height;

    if ( aspect > 0 ) {
        left *= aspect;
        right *= aspect;
    } else {
        bottom /= aspect;
        top /= aspect;
    }

    mat4 projection = Ortho( left, right, bottom, top, zNear, zFar );
    glUniformMatrix4fv( Projection, 1, GL_TRUE, projection );
}
```

```c
void
keyboard( unsigned char key, int x, int y )
{
    switch ( key ) {
    case 'q': case 'Q': case 033: // Escape key:
        exit( EXIT_SUCCESS );
        break;
    }
}
```

