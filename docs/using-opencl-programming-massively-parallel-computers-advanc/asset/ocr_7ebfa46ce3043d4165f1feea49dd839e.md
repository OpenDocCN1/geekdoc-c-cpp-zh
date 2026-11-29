```
SDL_SetVideoMode
SDL_Surface* SDL_SetVideoMode ( int width, int height, int bitsperpixel, Uint32 flags );
Set up a video mode with the specified width, height and bits-per-pixel.
```

```
SDL_GL_GetProcAddress
void * SDL_GL_GetProcAddress ( const char* proc );
This SDL function returns the address of the GL function proc, or NULL if the function is not found.
```

```
PFNGLGENBUFFERSPROC glGenBuffers;
PFNGLBINDBUFFERPROC glBindBuffer;
PFNGLBUFFERDATAPROC glBufferData;
PFNGLDELETEBUFFERSPROC glDeleteBuffers;
```

# Listing 3.70: Declaration of dynamically loaded OpenGL library functions

The window in the example is created using the SDL library. This library allows for simple creation of windows that contain the OpenGL context. The code for the C and C++ programming languages can be seen in listing 3.69. The first step is to initialize SDL using the function SDL_Init. Then the library parameter SDL_GL_DOUBLEBUFFER is set using SDL_GL_SetAttribute to instruct SDL that OpenGL will use double buffering — this is in order to make animation smoother. The actual window creation is done by the function SDL_SetVideoMode. This function creates a window with the OpenGL context and sets its parameters. The parameter SDL_OPENGL tells SDL that the created window is requested to also contain OpenGL. After SDL_SetVideoMode, OpenGL is ready to use. Everything that is system-dependent is done.

The next step is to get function addresses for OpenGL library functions that were added to the standard after version 1.1. This can be omitted on some systems (like Linux). The SDL function that allows for getting the OpenGL function address is called SDL_GL_GetProcAddress and can be seen in listing 3.69. These OpenGL functions declarations can be seen in listing 3.70. This code is for C and C++ and should be located at the beginning of the application after the include block. Note that these operations can be performed using GDI, GLX or CGL in Windows, Linux or MacOS X, respectively.

```
glGenBuffers
void glGenBuffers ( GLsizei n, GLuint *buffers );
Generate buffer object names
```

```
glBindBuffer
void glBindBuffer ( GLenum target, GLuint buffer );
Binds a named buffer object to target.
```