
```
__attribute__((reqd_work_group_size(BLOCK_SIZE, BLOCK_SIZE, 1)))
void matrix_mul_llx(
global FLOAT_TYPE *c,
const global FLOAT_TYPE *A,
const global FLOAT_TYPE *B,
int2 a, int2 b
) // (2)
{
// (3)
__local FLOAT_TYPE IA [BLOCK_SIZE] [BLOCK_SIZE];
const int lx = get_local_id(0);
const int gx = get_group_id(0);
const int x = get_global_id(0); // column
const int ly = get_local_id(1);
const int gy = get_group_id(1); // row
const int y = get_global_id(1);
int k, d;
FLOAT_TYPE sum = 0;
// (3)
for (k = 0; k < a.x; k += BLOCK_SIZE) {
// (4)
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
// (5)
IA [lx] [ly] = A [a.x * (gy * BLOCK_SIZE + ly) + k + lx];
// (6)
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
// (7)
for (d = 0; d < BLOCK_SIZE; d++) {
sum += IA [d] [ly] * B [b.x * (k + d) + x]; // using local memory!
}
}
c [b.x * y + x] = sum;
}
```

## Listing 3.62: Matrix multiplication with local memory used for caching the A matrix elements.

In figure 3.16, this phase for one row is marked by (5). The local memory buffer in the figure is shown as a square below the A matrix.

A very important element that appears in this version of matrix multiplication is the barrier. Memory synchronization must be used in order to ensure memory coherency. When any of the barriers is omitted, then the results of the multiplication are undefined. The first barrier ensures that all local memory reads are finished, so a work-item will not overwrite memory that is read by another work-item. The second barrier guarantees that reading from the local memory will occur only after the writes are done.

When the block fragment of A matrix is copied to the local memory, then the ordinary multiplication operation is performed — but this time using the local memory buffer instead of the global memory. This step is also marked on figure 3.16 by the

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_206_0.png)

Figure 3.16: Illustration of the first step to optimizing a matrix multiplication kernel.

(7) label. In the figure, it is for k = 12 and d = 1. The local memory is efficient for both coalesced and random access.

After this optimization, exactly the same bytes will be transferred from the global A matrix as is needed for computation. The only thing left is to optimize the reads from the B matrix, because it is still possible that multiple accesses to the global memory will slow down computation. This is very similar to the method presented before, so the figurative description is not needed. The kernel that uses local memory to optimize access to both A and B matrices is shown in listing 3.63.

## Result of Matrix Multiplication Optimization

The source code and the experiment are available on the attached disk. To show the possible performance gain thanks to this optimization the simple experiment was performed. The kernels that were presented in this subsection were executed for matrices of size 512 and the times for one run on idle computer with the GeForce GTS 250 – desktop graphic card – are as follows:

- matrix_mul: 0.028148 s
- matrix_mul_llx: 0.001601 s
- matrix_mul_ll1: 0.000643 s

The same kernels run on the host CPU present the following results:

- matrix_mul: 0.023549 s
- matrix_mul_llx: 0.106567 s
- matrix_mul_ll1: 0.108546 s

```
kernel
__attribute__((reqd_work_group_size(BLOCK_SIZE, BLOCK_SIZE, 1)))
void matrix_mul_ll1(
global FLOAT_TYPE *c,
const global FLOAT_TYPE *A,
const global FLOAT_TYPE *B,
int2 a, int2 b
) {
local FLOAT_TYPE lB [BLOCK_SIZE] [BLOCK_SIZE];
local FLOAT_TYPE lA [BLOCK_SIZE] [BLOCK_SIZE];
const int lx = get_local_id(0);
const int gx = get_group_id(0);
const int x = get_global_id(0); // column
const int ly = get_local_id(1);
const int gy = get_group_id(1);
const int y = get_global_id(1); // row
int t, dt;
FLOAT_TYPE sum = 0;
for (t = 0; t < a.x; t += BLOCK_SIZE) {
lB [ly] [lx] = B [b.x * t + (ly + ly) + gx * BLOCK_SIZE + lx];
lA [lx] [ly] = A [a.x * (gy * BLOCK_SIZE + ly) + t + lx];
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
for (dt = 0; dt < BLOCK_SIZE; dt++) {
sum += lA [dt] [ly] * lB [dt] [lx]; // using local memory!
}
}
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
c [b.x * y + x] = sum;
}
```

Listing 3.63: Optimized matrix multiplication kernel that uses local memory to cache both A and B matrix access.

The times were measured using OpenCL profiling functions. Remember that memory optimizations that are good for a GPU are not always good for a CPU. It is of course possible to run the same code on the GPU and on the CPU, but the performance may be different.

## 3.4. OpenCL and OpenGL

OpenGL is an open standard for generating computer graphics. It provides a state machine that allows for convenient graphical manipulations. For details about OpenGL, please refer to [18]. Implementations of this standard are available on most modern platforms. It is easy to notice that both OpenGL and OpenCL can operate on the same hardware. Imagine the situation when the results of OpenCL computations must be displayed on the screen. The first approach is to create separate OpenCL and OpenGL buffers and then copy the results via the host memory. This is obviously inefficient, due to the usage of the system bus to copy data.

OpenCL provides buffer sharing with OpenGL via the extensions mechanism described in section 3.1. The same memory region located on the graphics card can be used by an application that utilizes both OpenCL and OpenGL. The example presented here displays a simple lens effect in real time. It requires an OpenGL 2.1 and OpenCL 1.1 capable device. Most modern graphics cards are capable of running the example. The screenshot of the running example is depicted in figure 3.17. Note that to calculate this effect, the whole picture is processed in every frame.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_208_0.png)

Figure 3.17: The example program output

The example uses two buffers; the usual OpenCL buffer is for storing picture data, and the OpenGL pixel buffer is for destination texture. The second is the one that allows for cooperation of these two technologies.

The example does not provide full error checking, especially in the C version, because of simplicity requirements. The reader can easily add such functionality in a way similar to that described in section 2.7.

The example has been tested in Windows and Linux, but it should also be possible to run it on MacOS X with some minor changes.

### 3.4.1. Extensions Used

In order to use OpenCL-OpenGL memory buffer sharing, the drivers should support the following extensions and functions:

- OpenCL must support the cl_khr_gl_sharing extension. This is one of the standard extensions, so it is not necessary to use clGetExtensionFunctionAddress. The application's responsibility is to check if the extension is available for a given device

```
#if defined(__MACOSX__)
#include <OpenGL/gl.h>
#include <OpenGL/glu.h>
#else
#include <GL/gl.h>
#include <GL/glu.h>
#endif
```

Listing 3.64: OpenGL header files. This code is valid for both the C and the C++ example

- OpenGL must be in version 2.1 or higher. This is due to the usage of the functions glGenBuffers, glBindBuffer, glBufferData and glDeleteBuffers – defined in OpenGL standard version 1.5 – and the macro definitions that are from version 2.1

Note that almost every modern personal computer supports the following technologies, so the functionality presented in this section can be widely used in the consumer market – for example, in games and in the field of human-computer interaction.

### 3.4.2. Libraries

In order to make the code as portable as possible, the example uses a third-party library – Simple DirectMedia Layer. This library is freely available for many platforms like Windows, Linux and MacOS X. Its usage in the field is driven by the need for simplifying initialization code so the reader can focus on the issue of OpenCL–OpenGL cooperation. The SDL library is available per the terms of the GNU LGPL license and is mature enough that it is used in many commercial applications [19].

In the example, the SDL library is used for initialization of the OpenGL context and obtaining OpenGL 1.4 function addresses. Note that only core OpenGL 1.1 functions can always be linked during compilation.

### 3.4.3. Header Files

The application must include SDL, OpenGL and OpenCL header files. Listing 3.64 shows the usual way of including OpenGL header files.

The next important set of headers is for SDL. Listing 3.65 shows one of the ways to do it. Note that it is also possible to create an OpenGL context and window by using the system API, but it would make the example too complicated. SDL.h contains the core SDL API, and SDL_opengl.h basically allows SDL to use OpenGL. The SDL library is not the topic of this book, so it will not be described in detail. For more information about it, please see [19].

In order to properly create an OpenGL context, the application must obtain some system-specific information about OpenGL. In order to do so, glx.h or wgl.h must be included. The first defines API specific to Linux, and the second is for Windows API. In order to use the example on MacOS X, one must include CGLCurrent.h
