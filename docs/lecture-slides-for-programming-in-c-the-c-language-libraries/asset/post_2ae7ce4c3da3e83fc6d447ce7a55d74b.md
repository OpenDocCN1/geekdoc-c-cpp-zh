
- minimalist program using GLFW
- create window that is cleared to particular color

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1302_0.png)

```cpp
#include <cstdlib>
#include <GLFW/glfw3.h>

void display(GLFWwindow* window) {
    glClearColor(0.0, 1.0, 1.0, 0.0);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glfwSwapBuffers(window);
}

int main(int argc, char** argv) {
    if (!glfwInit()) {return EXIT_FAILURE;}
    glfwSwapInterval(1);
    GLFWwindow* window = glfwCreateWindow(512, 512, argv[0],
                                         nullptr, nullptr);
    if (!window) {
        glfwTerminate();
        return EXIT_FAILURE;
    }
    glfwMakeContextCurrent(window);
    glfwSetWindowRefreshCallback(window, display);
    while (!glfwWindowShouldClose(window)) {
        glfwWaitEvents();
    }
    glfwTerminate();
    return EXIT_SUCCESS;
}
```

- GLFW Reference Manual, http://www.glfw.org/docs/latest

## Section 5.5
## OpenGL Mathematics (GLM) Library

- open-source mathematics library for graphics software based on OpenGL Shading Language (GLSL)
- intended for use with OpenGL
- written in C++
- developed by Christophe Riccio
- provides classes and functions with similar naming conventions and functionality as in GLSL
- web site: http://glm.g-truc.net

## GLM Header Files

- library has numerous header files
- header files under glm directory
- all header files for core GLM functionality can be included by including header file glm.hpp
- for matrix transformation functionality, include gtc/matrix_transform.hpp
- for string conversion functionality, include gtx/string_cast.hpp
- for type value functionality, include gtc/type_ptr.hpp
- all identifiers placed in namespace glm

## Types

- provides vector and matrix types similar to GLSL
- vector types:
  - vec2, vec3, vec4
  - bvec2, bvec3, bvec4
  - ivec2, ivec3, ivec4
  - uvec2, uvec3, uvec4
  - dvec2, dvec3, dvec4
- matrix types:
  - mat2x2, mat2x3, mat2x4, mat2,
  - mat3x2, mat3x3, mat3x4, mat3,
  - mat4x2, mat4x3, mat4x4, mat4
  - dmat2x2, dmat2x3, dmat2x4, dmat2,
  - dmat3x2, dmat3x3, dmat3x4, dmat3,
  - dmat4x2, dmat4x3, dmat4x4, dmat4

- provides GLSL functions (e.g., inverse and transpose)
- provides functions that offer functionality similar to legacy OpenGL/GLU functions (e.g., rotate, scale, translate, frustum, ortho, lookAt, perspective, pickMatrix, project, and unProject)

```cpp
#include <iostream>
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <glm/gtx/string_cast.hpp>
#include <cmath>

int main() {
    glm::mat4 mv(1.0f);
    mv = mv * glm::lookAt(glm::vec3(0.0f, 0.0f, 0.0f),
                          glm::vec3(1.0f, 0.0f, 0.0f),
                          glm::vec3(0.0f, 0.0f, 1.0f));
    mv = mv * glm::translate(mv, glm::vec3(1.0f, 1.0f, 1.0f));
    mv = mv * glm::rotate(mv, glm::radians(90.0f),
                          glm::vec3(0.0f, 0.0f, 1.0f));
    mv = mv * glm::scale(mv, glm::vec3(1.0f, 1.0f, 2.0f));
    glm::mat4 p = glm::perspective(glm::radians(90.0f), 1.0f,
                                   1.0f, 2.0f);
    glm::mat4 mvp = p * mv;
    glm::vec4 v(1.0f, -1.0f, -1.0f, 1.0f);
    std::cout << glm::to_string(glm::vec3(mv * v)) << '\n';
    std::cout << glm::to_string(glm::vec3(mvp * v)) << '\n';
    std::cout << glm::radians(180.0f) << '\n';
    std::cout << glm::degrees(M_PI) << '\n';
}
```

```cpp
#include <GL/glew.h>
#include <GL/gl.h>
#include <glm/glm.hpp>
#include <glm/gtc/type_ptr.hpp>

void setUniform(GLint loc) {
    glm::mat4 m(1.0f);
    // ...
    glUniform4fv(loc, 4, glm::value_ptr(m));
}
```

## Section 5.6
## Open Graphics Library (OpenGL)

- application programming interface (API) for high-performance high-quality 2-D and 3-D graphics rendering
- most widely adopted 2-D and 3-D graphics API in industry
- bindings for numerous programming languages (i.e., C, Java, and Fortran)
- focus exclusively on C language binding herein
- window-system and operating-system independent
- available on all mainstream systems (e.g., Microsoft Windows, OS X, and Linux/Unix)
- vendor-neutral, controlled by independent consortium with many organizations as members (including companies such as Intel, NVIDIA, and AMD)
- official web site: http://www.opengl.org
- OpenGL ES provides (simplified) subset of OpenGL API for embedded systems (e.g., mobile phones, game consoles, personal navigation devices, personal media players, automotive systems, settop boxes)

## OpenGL Functionality

- geometric primitives include points, line segments, and triangles
- arrange geometric primitives in 3-D space and select desired vantage point for viewing composed scene
- calculate colors of objects (e.g., by explicit assignment, lighting, texture mapping, or combination thereof)
- convert mathematical description of objects to pixels on screen (i.e., rasterization)
- can eliminate hidden parts of objects (via depth buffering), perform antialiasing, and so on
- some functionality relies on shaders provided by application program
- only concerned with rendering
- no mechanism provided for creating windows or obtaining user input (e.g., via mouse or keyboard)
- another library must be used in conjunction with OpenGL in order to manage windows and handle user input

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1315_0.png)

- main responsibility of application is to provide graphics data to GPU
- application program running on CPU sends graphics data to GPU
- programs running on GPU called shaders control rendering
- GPU performs all rendering
- high performance achieved by offloading rendering work to GPU, with GPU being highly specialized for rendering
- image formed and stored in framebuffer
- shaders written in OpenGL Shading Language (GLSL)
- application program uses OpenGL to compile and link shader source code to yield executable shader program that runs on GPU

- OpenGL is state machine
- OpenGL functions can be roughly classified into two categories:
  - primitive generation
  - state management
- primitive-generation functions:
  - produce graphics output if primitive is visible
  - how vertices are processed and appearance of primitive controlled by OpenGL state
- state-management functions:
  - enabling/disabling OpenGL functionality (e.g., depth buffering)
  - configuring shader programs
  - setting/querying shader variables

## Contexts and Profiles

- feature that may be removed in future version of OpenGL is said to be deprecated
- profile defines subset of OpenGL functionality targeted to specific application domains
- two profiles: core and compatibility
- core profile provides functionality mandated by particular version of OpenGL (which does not include deprecated and removed features)
- compatibility profile restores support for all functionality that has been removed from OpenGL
- all OpenGL implementations must support core profile, but are not required to support compatibility profile
- for given profile, two types of contexts: full or forward compatible
- forward compatible context does not support deprecated features from profile
- full context supports deprecated features from profile

- header files for OpenGL located in GL (or OpenGL) directory
- definitions necessary for OpenGL can be found in header file gl.h
- above header file provides definitions of all constants and data types (e.g., GLint and GLfloat) and function declarations for OpenGL
- on some platforms, in order to access newer OpenGL functionality, may need to include glew.h (typically in GL directory) before gl.h
- normally, OpenGL used in conjunction with another helper library such as GLFW or GLUT
- other helper libraries also have header files of their own that must be included
- often header files for helper libraries include gl.h
