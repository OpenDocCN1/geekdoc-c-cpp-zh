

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

清单 3.72: 可与 OpenGL 上下文共享数据的 OpenCL 上下文初始化。C 编程语言示例

两段代码执行相同的操作。首先，调用函数 contextFromTypeEGL。该函数在前一小节中已描述。接下来，使用函数 createProgramBin 初始化 OpenCL 程序。该函数是在前面章节中介绍的。程序加载方法在 2.12.3 节中有所描述。命令队列也以通常方式初始化。它是一个标准的按序命令队列。生成镜头效果的内核存储在名为 lensEffectKernel 的内核对象中。

读者可能会注意到，普通 OpenCL 设置与这里介绍的初始化之间的差异非常小。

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

清单 3.73: 可与 OpenGL 上下文共享数据的 OpenCL 上下文初始化。C++ 编程语言示例

## 3.4.7. 为 OpenGL 和 OpenCL 创建缓冲区

OpenGL 包含一种称为像素缓冲区对象（PBO）的对象类型。这种对象是 OpenGL 中可用的缓冲区类型之一。它可以存储关于点的信息——例如，图像。这些对象与用于存储顶点信息的顶点缓冲区对象非常相似。

处理 PBO 的函数是在 OpenGL 1.4 中引入的，示例中使用的函数和定义来自 2.1 版本，该版本在大多数现代图形硬件上受支持。PBO 可以轻松用作纹理源。

如果创建的 OpenCL 上下文绑定到 OpenGL 上下文，则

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

清单 3.74: 检查给定设备上是否存在扩展的简单方法。C++ 代码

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

清单 3.75: OpenCL 对象初始化 – C 示例

```
void initOpenCL() {
  context = contextFromTypeGL(CL_DEVICE_TYPE_GPU);
  listDevicesInContext(context);
  program = createProgramBin(context, "kernel/oclgl.cl");
  queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>()[0], 0);
  lensEffectKernel = cl::Kernel(program, "lensEffect");
}
```

清单 3.76: OpenCL 对象初始化 – C++ 示例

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

清单 3.77: 用于存储纹理和缓冲区的全局变量和类型。C 源代码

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

清单 3.78: 用于存储纹理和缓冲区的全局变量和类型。C++ 源代码

PBO 可以与 OpenCL 全局内存共享同一内存区域。这允许 OpenCL 程序使用 PBO。

要将 PBO 显示为纹理，必须创建相同大小的纹理。在显示此类纹理之前，必须指示 OpenGL 将 PBO 绑定为纹理的像素源。

总结：OpenGL 与 OpenCL 完全协作所需的对象如下：

- 像素缓冲区对象 - 对 OpenGL 可见并将存储图像数据的缓冲区。
- OpenGL 纹理 - 该对象由 OpenGL 直接使用，其源可以绑定到 PBO。
- OpenCL 缓冲区 – 以特殊方式创建，以便它将使用与 PBO 相同的内存区域。

出于方便，可以将这三个对象分组，示例中也是如此。这些三个对象的全局变量和分组类型在清单 3.77 和 3.78 中分别为 C 和 C++ 进行了介绍。

这些示例部分定义了 TextureBufferShared 类型，用于分组纹理、PBO 和 OpenCL 内存对象。myTexture 中定义的对象将用作镜头效果滤镜的输出。在这些清单中，还定义了

```
void createPixelBufferObject(GLuint* pbo, int width, int height) {
  glGenBuffers(1, pbo);
  glBindBuffer(GL_ARRAY_BUFFER, *pbo);
  glBufferData(GL_ARRAY_BUFFER, sizeof(GLubyte) * width * height * 4, NULL,
               GL_DYNAMIC_DRAW);
  glBindBuffer(GL_ARRAY_BUFFER, 0);
}
```

清单 3.79: 创建像素缓冲区对象

OpenCL 内存缓冲区 inputPicture。此缓冲区用于存储原始、未更改的图片，该图片将用于镜头效果。

### 像素缓冲区对象的初始化

PBO 初始化在清单 3.79 中介绍。此代码对示例的 C 和 C++ 版本均有效。

PBO 创建类似于 OpenGL 纹理对象的创建。步骤如下：

- 生成一个缓冲区。函数 glGenBuffers 也可以生成多个缓冲区，但对于此演示来说，这不是必需的。
- 选择新创建的缓冲区。这是使用带有参数 GL_ARRAY_BUFFER 的函数 glBindBuffer 完成的，该参数将缓冲区绑定到 OpenGL 数组缓冲区，以便可以使用和配置它。
- 使用函数 glBufferData 创建并初始化所选缓冲区对象的数据存储。
- 解绑缓冲区。这是通过函数 glBindBuffer 完成的，缓冲区编号等于 0。

请注意，这是一系列命令。这是因为 OpenGL 是描述状态机的标准，因此某些操作必须以这种方式完成。

### OpenGL 纹理的初始化

另一个重要元素是 OpenGL 纹理对象，或简称为纹理。这是一个存储图像数据的对象，该数据可以映射到 3D 和 2D 图形。在示例中，此纹理映射到填充整个应用程序窗口的正方形。

效果结果通过此纹理显示。生成纹理的函数可以在清单 3.80 中看到。这对示例的 C 和 C++ 版本均有效。此函数首先为 OpenGL 创建一个纹理对象。这是通过使用 API 函数 glGenTextures 完成的。下一步类似于 PBO 创建中的步骤 – 使用函数 glBindTexture 将纹理绑定到当前 2D 纹理对象。下一步是使用函数 glPixelStorei 设置纹理对齐。这是将应用于行的值。默认值为 4，意味着每行的长度都可被 4 整除。在示例中，对齐设置为 1，因此纹理的大小将始终是

