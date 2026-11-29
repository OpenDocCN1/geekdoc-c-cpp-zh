
```
cl_context contextFromTypeEGL(cl_device_type devtype) {
  int i;
  cl_context context = NULL;
  cl_platform_id *platforms;
  cl_device_id devices[1];
  cl_context_properties cps[7];
  cl_uint devices_n, nplatforms_n;
  clGetPlatformIDs(0, NULL, &platforms_n);
  platforms = (cl_platform_id *)malloc(sizeof(cl_platform_id) * (platforms_n + 1));
  clGetPlatformIDs(platforms_n, platforms, &platforms_n);
  for (i = 0; i < platforms_n; i++) {
    clGetDeviceIDs(platforms[i], devtype, 0, NULL, &devices_n);
    if (devices_n > 0) {
      clGetDeviceIDs(platforms[i], devtype, 1, devices, NULL);
#ifdef WIN32
      cps[0] = CL_GL_CONTEXT_KHR;
      cps[1] = (cl_context_properties)wglGetCurrentContext();
      cps[2] = CL_WGL_HDC_KHR;
      cps[3] = (cl_context_properties)wglGetCurrentDC();
      cps[4] = CL_CONTEXT_PLATFORM;
      cps[5] = (cl_context_properties)platforms[i];
#else
      cps[0] = CL_GL_CONTEXT_KHR;
      cps[1] = (cl_context_properties)wglGetCurrentContext();
      cps[2] = CL_WGL_HDC_KHR;
      cps[3] = (cl_context_properties)wglGetCurrentDC();
      cps[4] = CL_CONTEXT_PLATFORM;
      cps[5] = (cl_context_properties)platforms[i];
#endif
      cps[6] = 0;
      context = clCreateContext(cps, 1, &devices[0], NULL, NULL, NULL);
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

```
cl::Context contextFromTypeGL(cl_device_type devtype) {
  std::vector<cl::Device> devices;
  std::vector<cl::Device> device;
  std::vector<cl::Platform> platforms;
  cl::Platform::get(&platforms);

  for (size_t i = 0; i < platforms.size(); i++) {
    try {
      platforms[i].getDevices(devtype, &devices);
      if (devices.size() > 0) {
        for (size_t j = 0; j < devices.size(); j++) {
          if (checkExtension(devices[j], "cl_khr_gl_sharing")) {
#if defined(linux)
            cl_context_properties cps[] = {
              CL_GL_CONTEXT_KHR, (cl_context_properties)glXGetCurrentContext(),
              CL_GL_DISPLAY_KHR, (cl_context_properties)glXGetCurrentDisplay(),
              CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[i])(),
              0
            };
#else
            cl_context_properties cps[] = {
              CL_GL_CONTEXT_KHR, (cl_context_properties)wglGetCurrentContext(),
              CL_WGL_HDC_KHR, (cl_context_properties)wglGetCurrentDC(),
              CL_CONTEXT_PLATFORM, (cl_context_properties)(platforms[i])(),
              0
            };
#endif

            device.push_back(devices[j]);
            return cl::Context(device, cps, NULL, NULL);
          }
        }
      }
    } catch (cl::Error e) { // this is thrown in case of 0 devices of specified type
      // nothing to be done here
    }
  }
  throw cl::Error(-1, "No such device");
}
```

Listing 3.73: Initialization of OpenCL context that can share data with OpenGL context. The example in C++ programming language

## 3.4.7. Creating Buffer for OpenGL and OpenCL

OpenGL contains an object type called the pixel buffer object (PBO). This kind of object is one of the types of buffers available for OpenGL. It can store information about points – for example, the image. These objects are very similar to the vertex buffer objects for storing vertex information.

Functions for handling PBOs were introduced in OpenGL 1.4, and the functions and definitions used in the example are from version 2.1, which is supported on most modern graphics hardware. A PBO can easily be used as a texture source.

If an OpenCL context is created that is bound to an OpenGL context, then the

```
int checkExtension(cl::Device d, const char *ext) {
  std::string extensions = d.getInfo<CL_DEVICE_EXTENSIONS>();
  std::istringstream iss(extensions);
  while (iss) {
    std::string extname;
    iss >> extname;
    if (extname.compare(ext) == 0) {
      return 1;
    }
  }
  return 0;
}
```

Listing 3.74: Simple checking for the presence of an extension on given device. The C++ code

```
int initOpenCL() {
  cl_int r;
  context = contextFromTypeGL(CL_DEVICE_TYPE_GPU);
  if (context == NULL)
    errorCheck(CL_INVALID_ARG_VALUE, "Could not create context");
  listDevicesInContext(context);
  program = createProgramBin(context, "kernel/oclgl.cl", NULL);
  if (program == NULL)
    errorCheck(CL_INVALID_ARG_VALUE, "Could not create program");
  cl_device_id devices[1];
  clGetContextInfo(context, CL_CONTEXT_DEVICES,
                   sizeof(cl_context_info), devices, NULL);
  queue = clCreateCommandQueue(context, devices[0], 0, &r);
  errorCheck(r, "Could not create command queue");
  lensEffectKernel = clCreateKernel(program, "lensEffect", &r);
  errorCheck(r, "Could not create kernel");
  return 0;
}
```

Listing 3.75: Initialization of OpenCL objects – the C example

```
void initOpenCL() {
  context = contextFromTypeGL(CL_DEVICE_TYPE_GPU);
  listDevicesInContext(context);
  program = createProgramBin(context, "kernel/oclgl.cl");
  queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0], 0);
  lensEffectKernel = cl::Kernel(program, "lensEffect");
}
```

Listing 3.76: Initialization of OpenCL objects – the C++ example

```
typedef struct TextureBufferShared {
  int width, height;
  GLuint gl_texture_id;
  GLuint gl_buffer_id;
  cl_mem cl_tex_buffer;
} TextureBufferShared;

cl_mem inputPicture;
TextureBufferShared myTexture;
```

Listing 3.77: Global variables and types for storing textures and buffers. The C source code

```
typedef struct TextureBufferShared {
  int width, height;
  GLuint gl_texture_id;
  GLuint gl_buffer_id;
  cl::Memory cl_tex_buffer;
} TextureBufferShared;

cl::Buffer inputPicture;
TextureBufferShared myTexture;
```

Listing 3.78: Global variables and types for storing textures and buffers. The C++ source code

PBOs can share the same memory region as the OpenCL global memory. This allows for the usage of PBOs by the OpenCL program.

In order to display a PBO as a texture, the texture of the same size must be created. Before displaying such a texture, OpenGL must be instructed to bind the PBO as a pixel source for the texture.

To sum up: The objects needed for full cooperation between OpenGL and OpenCL are:

- Pixel buffer object - the buffer that will be visible for OpenGL and will store image data.
- OpenGL texture - this object is directly used by OpenGL and its source can be bound to the PBO.
- OpenCL buffer – created in such a special way that it will use the same memory region as the PBO.

These three objects can be grouped for convenience, and it is done in this way in the example. The global variables and the type for grouping these three objects together are presented in listings 3.77 and 3.78 for C and C++.

These example parts define the TextureBufferShared type that groups texture, PBO and OpenCL memory objects. The objects defined in myTexture will be used as an output of the lens effect filter. In these listings, there is also a defined

```
void createPixelBufferObject(GLuint* pbo, int width, int height) {
  glGenBuffers(1, pbo);
  glBindBuffer(GL_ARRAY_BUFFER, *pbo);
  glBufferData(GL_ARRAY_BUFFER, sizeof(GLubyte) * width * height * 4, NULL,
               GL_DYNAMIC_DRAW);
  glBindBuffer(GL_ARRAY_BUFFER, 0);
}
```

Listing 3.79: Creation of pixel buffer object

OpenCL memory buffer called inputPicture. This buffer is for storing the original, unchanged picture that will be used for the lens effect.

### Initialization of Pixel Buffer Object

PBO initialization is presented in listing 3.79. This code is valid for both C and C++ versions of the example.

PBO creation is similar to the creation of an OpenGL texture object. The procedure is as follows:

- Generate one buffer. The function glGenBuffers can also produce multiple buffers, but for this demonstration it is not necessary.
- Select the newly created buffer. This is done using the function glBindBuffer with the parameter GL_ARRAY_BUFFER that binds the buffer to the OpenGL array buffer so it can be used and configured.
- Create and initialize a selected buffer object's data store using function glBufferData.
- Unbind the buffer. This is done by the function glBindBuffer with the buffer number equal to 0.

Note that this is a sequence of commands. It is because OpenGL is a standard that describes a state machine, so some operations must be done in this way.

### Initialization of OpenGL Texture

Another important element is an OpenGL texture object or, briefly, texture. This is an object that stores image data that can be mapped to the 3D and 2D figures. In the example, this texture is mapped to the square that fills the whole application window.

The effect results are displayed via this texture. The function that generates the texture can be seen in listing 3.80. This is valid for both C and C++ versions of the example. This function first creates one texture object for OpenGL. This is done by using the API function glGenTextures. The next step is similar to the one from creation of PBO – bind the texture to the current 2D texture object using the function glBindTexture. The next step is to set the texture alignment using the function glPixelStorei. This is the value that will be applied to the rows. The default is 4, meaning that every row will be of a length divisible by 4. In the example, the alignment is set to 1, so the size of the texture will always be
