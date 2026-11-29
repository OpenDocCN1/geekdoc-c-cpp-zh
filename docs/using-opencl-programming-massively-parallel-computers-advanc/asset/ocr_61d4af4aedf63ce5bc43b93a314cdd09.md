```
```c
#ifndef cl_khr_gl_sharing
#define cl_khr_gl_sharing 1
typedef cl_uint cl_gl_context_info;
#define CL_INVALID_GL_SHAREGROUP_REFERENCE_KHR -1000
#define CL_CURRENT_DEVICE_FOR_GL_CONTEXT_KHR 0x2006
#define CL_DEVICES_FOR_GL_CONTEXT_KHR 0x2007
#define CL_GL_CONTEXT_KHR 0x2008
#define CL_EGL_DISPLAY_KHR 0x200A
#define CL_GLX_DISPLAY_KHR 0x200A
#define CL_WGL_HDC_KHR 0x200B
#define CL_CGL_SHAREGROUP_KHR 0x200C
typedef CL_API_ENTRY cl_int (CL_API_CALL *clGetGLContextInfoKHR_fn)(
    const cl_context_properties * properties,
    cl_gl_context_info param_name,
    size_t param_value_size,
    void * param_value,
    size_t * param_value_size_ret);
#endif
```
```

Listing 3.8: The declarations for cl_khr_gl_sharing taken from <cl_gl.h> (see also [10])

as OpenCL. This allows for omitting memory transfers when the results of OpenCL computations are meant to be displayed.

This extension is not included in the standard version, because some devices do not support OpenGL. For example, some devices provide only computation capabilities and therefore do not support OpenGL.

Consider the following as a short explanation of API extensions usage. The example tries to get the function clGetGLContextInfoKHR that is part of the cl_khr_gl_sharing extension.

The first step is to declare functions and constants in header file. Because the example uses one of the standard extensions (the extension from cl_khr family), the declarations are already available in <cl_gl.h>. The declarations code can be seen in listing 3.8.

The example usage in the application can be seen in listings 3.9 and 3.10. This code tries to obtain the clGetGLContextInfoKHR function in order to enable its usage later on.

The C code example can be seen in listing 3.9. The function variable is defined in this listing on the line marked by (1). The first action that has to be done is checking if the extension is available. In order to do so, the application gets the string representing the list of available extensions - it is done in the lines marked by (2). The actual checking if the cl_khr_gl_sharing is in the extensions list can be seen in the fragment marked by (3). If the extension is found, then the function address can be obtained. This is done in (5). Note that the function clGetExtensionFunctionAddress returns (void *) that is a data pointer. This is analogous to the POSIX standard function dlsym. This can raise a warning on some