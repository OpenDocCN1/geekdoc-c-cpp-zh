```
exit( EXIT_FAILURE );
}
delete [ ] s.source;
glAttachShader( program, shader );
}
// link and error check
glLinkProgram(program);
GLint linked;
glGetProgramiv( program, GL_LINK_STATUS, &linked );
if ( !linked ) {
    std::cerr << "Shader program failed to link" << std::endl;
    GLint logSize;
glGetProgramiv( program, GL_INFO_LOG_LENGTH, &logSize);
    char* logMsg = new char[logSize];
glGetProgramInfoLog( program, logSize, NULL, logMsg );
    std::cerr << logMsg << std::endl;
    delete [ ] logMsg;
exit( EXIT_FAILURE );
}
// use program object
glUseProgram(program);
return program;
}
} // Close namespace Angel block
```

# A.2 SIERPINSKI GASKET PROGRAM

# A.2.1 Application Code

```
// Two-Dimensional Sierpinski Gasket
// Generated using randomly selected vertices and bisection
```

```
#include "Angel.h"
const int NumPoints = 5000;

void
init( void )
{
    vec2 points[NumPoints];
```