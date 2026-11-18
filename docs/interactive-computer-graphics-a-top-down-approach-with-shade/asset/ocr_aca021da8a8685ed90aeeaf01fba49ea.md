issues), increasingly manufacturers of commodity graphics cards are providing Linux drivers that allow Linux users to take advantage of the cards’ capabilities.

The programs that follow use the GLUT library for interfacing with the window system. The naming of the functions follows the OpenGL Programming Guide and the GLUT Users Guide. These programs share much of the same code. You should find functions, such as the reshape callback, the initialization function, and the main function, almost identical across the programs. Consequently, only the first instance of each function contains extensive comments.

In all these programs, illustration of graphical principles, other than efficiency, was the most important design criterion. You should find numerous ways to extend these programs and to make them run more efficiently. In some instances, the same visual results can be generated in a completely different manner, using OpenGL capabilities other than the ones we used in the sample program.

The following programs include:

+   1. InitShader function
+   2. A program that generates 5000 points on the Sierpinski gasket (Chapter 2)
+   3. A version of the gasket program using recursion (Chapter 2)
+   4. Rotating-cube program sending rotation angles to GPU (Chapter 3)
+   5. Cube viewing with perspective (Chapter 4)
+   6. Rotating shaded cube (Chapter 5)
+   7. Shaded recursively generated sphere with per-fragment lighting (Chapter 5)
+   8. Rotating cube with texture (Chapter 7)
+   9. Tree-based figure program (Chapter 8)
+   10. Teapot renderer (Chapter 10)

# A.1 SHADER INITIALIZATION FUNCTION

# A.1.1 Application Code

```
#include "Angel.h" // Book header file

namespace Angel {

// Create a NULL-terminated string by reading the provided file
static char *
readShaderSource(const char* shaderFile)
{
    FILE* fp = fopen(shaderFile, "r");

    if (fp == NULL) { return NULL; }

    fseek(fp, 0L, SEEK_END);
    long size = ftell(fp);
```