```
radius = 1.0;
theta = 0.0;
phi = 0.0;
break;
}
glutPostRedisplay( void );
}
```

```
////////////////////////////
void reshape( int width, int height )
{
    glViewport( 0, 0, width, height );
}
```

```
////////////////////////////
int main( int argc, char **argv )
{
    glutInit( &argc, argv );
    glutInitDisplayMode( GLUT_RGBA | GLUT_DOUBLE | GLUT_DEPTH );
    glutInitWindowSize( 512, 512 );
    glutCreateWindow( "Color Cube" );

    glewInit( void );

    init( void );

    glutDisplayFunc( display );
    glutKeyboardFunc( keyboard );
    glutReshapeFunc( reshape );

    glutMainLoop( void );

    return 0;
}
```

# A.5.2 Vertex Shader

```
in vec4 vPosition;
in vec4 vColor;
out vec4 color;

uniform mat4 model_view;
uniform mat4 projection;
```