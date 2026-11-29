```
#if defined(__APPLE__) || defined(__MACOSX)
#include <OpenCL/cl.h>
#else
#include <CL/cl.h>
#endif
```

Listing 2.110: OpenCL header files.

```
cl_float "x", "y", "z"; // vectors
cl_float a; // scalar
cl_int n; // vector size
```

Listing 2.111: Variable types.

```
cl_int ret; // this variable is for storing error codes
cl_context context; // computation context
cl_command_queue queue; // command queue
```

Listing 2.112: Global variables.

are usually the same as on the host CPU. The result of this operation can be seen in listing 2.111.

The next important thing is to create global variables holding the most important OpenCL objects. The code performing this operation can be seen in listing 2.112.

The first one, `ret`, is usually underestimated. It will be used to check the status codes of invoked API calls. It is a good practice to check it always – or at least every time something unexpected can happen. This will allow finding bugs in every stage of development and excluding situations which are triggered by hardware without enough resources for some tasks. In the examples, the exit codes are sometimes omitted, but this is in order to keep things clear and easy to understand.

The variable `context` is used for holding the computation context. This element of OpenCL is described in more detail in section 2.5.

The next one, `queue`, holds the command queue. Only one command queue will be created in this computation context. This object is also described in detail in section 2.8. The code in listing 2.113 shows initialization of the context and the command queue.

In development versions of OpenCL standard, these steps could be omitted; but the final version does not allow for the implementation to guess what platform to choose. In the current version, it is necessary to get the list of available OpenCL platforms. The function `clGetPlatformIDs` gets the list of them. This example needs only one.

The next step is to prepare `context_properties`. This array specifies a list of context property names and their corresponding desired values. Each property name is immediately followed by the corresponding desired value, and the list is terminated with 0. This is needed to select the platform.