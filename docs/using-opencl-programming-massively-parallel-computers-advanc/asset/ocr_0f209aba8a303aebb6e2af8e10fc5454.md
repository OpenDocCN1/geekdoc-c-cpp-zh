```
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.h>
#else
#include <CL/cl.h>
#endif
```

Listing 2.1: Common include section of OpenCL application – C code.

```
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.hpp>
#else
#include <CL/cl.hpp>
#endif
```

Listing 2.2: Common include section of OpenCL application – C++ code.

platforms and select one. Different OpenCL implementations can use different library names, but an application needs to be linked to libOpenCL or OpenCL.dll or OpenCL.framework – or whatever library format is supported.

# 2.2.3. Compilation

OpenCL is platform-independent and does not need any additional compilers. The only thing a programmer must perform in order to compile his application successfully is to link it against the OpenCL library. The common library name is OpenCL, with prefixes and suffixes adequate to a given operating system. The example compilations using free compilers on different operating systems would be:

+   1. The example compilation on Linux is:
+   
+   gcc SomeExample.c -o SomeExample -lopenCL
+   
+   2. The compilation on Windows MinGW would look like:
+   
+   gcc SomeExample.c -o SomeExample \
+   -lopenCL -static-libstdc++ -static-libgcc
+   
+   3. And the compilation on Mac would be:
+   
+   gcc SomeExample.c -o SomeExample -framework OpenCL

# 2.3. Platforms and Devices

To describe the OpenCL context and many other elements of this standard, some terms have to be introduced. The OpenCL standard defines a platform as: