```
cl_context contextFromTypeEGL(cl_device_type devtype) {
  int i;
  cl_context context = NULL;
  cl_platform_id *platforms;
  cl_device_id devices [1];
  cl_context_properties cps [7];
  cl_uint devices_n, nplatforms_n;
  clGetPlatformIDs(0, NULL, &platforms_n);
  platform
  forms_id = (malloc(sizeof(cl_platform_id) * (platforms_n + 1)));
  clGetPlatformIDs(platforms_n, platforms, &platforms_n);
  for (i = 0; i < platforms_n; i++) {
    clGetDeviceIDs(platforms [i], devtype, 0, NULL, &devices_n);
    if (devices_n > 0) {
      clGetDeviceIDs(platforms [i], devtype, 1, devices, NULL);
      #ifdef WIN32 // Linux
      cps [0] = CL_GL_CONTEXT_KHR;
      cps [1] = (cl_context_properties)wglGetCurrentContext();
      cps [2] = CL_WGL_HDC_KHR;
      cps [3] = (cl_context_properties)wglGetCurrentDC();
      cps [4] = CL_CONTEXT_PLATFORM;
      cps [5] = (cl_context_properties)platforms [i];
      #else // Win32
      cps [0] = CL_GL_CONTEXT_KHR;
      cps [1] = (cl_context_properties)wglGetCurrentContext();
      cps [2] = CL_WGL_HDC_KHR;
      cps [3] = (cl_context_properties)wglGetCurrentDC();
      cps [4] = CL_CONTEXT_PLATFORM;
      cps [5] = (cl_context_properties)platforms [i];
      #endif
      cps [6] = 0;
      context = clCreateContext(cps, 1, &devices [0], NULL, NULL, NULL);
      break;
    }
  }
  free(platforms);
  return context;
}
```

Listing 3.72: Initialization of OpenCL context that can share data with OpenGL context. Example in C programming language

Both codes perform the same operations. First, the function contextFromTypeEGL is called. This function was described in a previous subsection. Next, it initializes the OpenCL program using the function createProgramBin. This function is the one presented in previous sections. The methods for loading the program were described in section 2.12.3. The command queue is also initialized in the usual way. It is a standard in-order command queue. The kernel that generates the lens effect is stored in the kernel object called lensEffectKernel.

The reader may notice that the differences between the normal OpenCL setup and the initialization presented here are very small.