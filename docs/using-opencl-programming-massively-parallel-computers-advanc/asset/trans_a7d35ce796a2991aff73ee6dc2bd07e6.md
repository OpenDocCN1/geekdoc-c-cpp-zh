

```c
void createTextureObject(GLuint *texture, int w, int h) {
    glGenTextures(1, texture);
    glBindTexture(GL_TEXTURE_2D, *texture);
    glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA8, w, h, 0, GL_RGBA, GL_UNSIGNED_BYTE,
        NULL);
}
```

### 清单 3.80：创建 OpenGL 纹理对象及其设置

与像素数量相同。事实上，对于此示例，默认对齐方式也能很好地工作，因为图像大小为 512 x 512，即可被 4 整除。

```c
void glGenTextures ( GLsizei n, GLuint *textures );
```

此函数生成纹理名称。

```c
void glBindTexture(GLenum target, GLuint texture );
```

此函数将命名纹理绑定到纹理目标。

```c
void glPixelStorei ( GLenum pname, GLint param );
```

此函数设置像素存储模式。

```c
void glTexParameteri ( GLenum target, GLenum pname, GLint param );
```

此函数设置纹理参数。

函数 glTexParameteri 配置与数据物理存储无关的纹理选项。必须设置纹理过滤器才能正确显示纹理。这是因为 OpenGL 规范 [21]。此过滤器负责纹理像素的插值。GL_LINEAR 表示过滤器将进行线性插值。另一个选项是 GL_NEAREST，它将仅选择最近的像素值。还有用于 mipmap 纹理的选项，但这不是当前讨论的主题。

最后一步是为纹理创建存储空间。这是使用函数 glTexParameteri 完成的。此函数为纹理分配内存并设置存储方法。GL_RGBA8 表示纹理将作为红色、绿色、

```c
TextureBufferShared prepareSharedTexture(int w, int h) {
    cl_int r;
    TextureBufferShared t;
    t.width = w;
    t.height = h;
    // generate texture
    createPixelBufferObject(&t.gl_buffer_id, w, h);
    // create texture
    createTextureObject(&t.gl_texture_id, w, h);
   // create OpenCL texture object that shares memory with OpenGL PBO
   t.cl_tex_buffer = clCreateFromGLBuffer(context,
              CL_MEM_READ_WRITE, t.gl_buffer_id, &r);
   errorCheck(r, "Could not create memory object from GL object");
   return t;
}
```

### 清单 3.81：PBO、OpenGL 纹理和 OpenCL 缓冲区的准备 – C 代码

```cpp
TextureBufferShared prepareSharedTexture(int w, int h) {
    TextureBufferShared t;
    t.width = w;
    t.height = h;
    // create shared buffer
    createPixelBufferObject(&t.gl_buffer_id, w, h);
    // create texture
    createTextureObject(&t.gl_texture_id, w, h);
   // create OpenCL buffer that shares data with PBO
   t.cl_tex_buffer = cl::BufferGL(context, CL_MEM_READ_WRITE, t.gl_buffer_id);
   return t;
}
```

### 清单 3.82：PBO、OpenGL 纹理和 OpenCL 缓冲区的准备 – C++ 代码

蓝色和 alpha 值。每个颜色值的大小为 8 位，因此一个像素将为 4 字节。GL_UNSIGNED_BYTE 使纹理数据作为无符号字节存储。请注意，纹理的类型和大小与函数 createPixelBufferObject 创建的 PBO 兼容。

## 绑定缓冲区

创建 PBO、纹理和 OpenCL 缓冲区的函数可以在 C 和 C++ 的清单 3.81 和 3.82 中看到。

此函数使用先前描述的函数来创建 PBO 和纹理。

此片段中使用的最重要命令分别为 C 和 C++ 的 clCreateFromGLBuffer 和 cl::BufferGL。cl::BufferGL 实际上是使用 OpenGL PBO 的 OpenCL 缓冲区对象的构造函数。此构造函数获取 OpenCL 上下文和 PBO 对象标识符，以生成使用 OpenGL 内存的 cl::BufferGL 对象。函数 clCreateFromGLBuffer 提供相同的功能。此函数也获取 OpenCL 上下文和 PBO，以生成使用 PBO 内存的 cl_mem 缓冲区。请注意，在创建与 PBO 共享内存的 OpenCL 缓冲区对象后，内存由 OpenGL 系统拥有，因此 OpenCL 暂时无法使用它。解决方案将在以下小节中介绍。

## 主初始化函数

示例中使用的完整初始化函数可以在 C 和 C++ 的清单 3.83 和 3.84 中看到。此函数汇集了先前小节中显示的片段初始化函数，并还将图片从磁盘加载到 OpenCL 缓冲区。请注意初始化顺序：

- 将保存 OpenGL 上下文的 SDL 窗口的初始化以及上下文本身的初始化。
- 接下来 – OpenGL 功能的初始化。这是可能的，因为 OpenGL 窗口和上下文已准备就绪。
- 完成这些步骤后，是时候初始化 OpenCL 了。实际上，这可以在 OpenGL 上下文创建后立即完成。
- OpenGL 和 OpenCL 对象的初始化。这是最后完成的，因为它依赖于所有先前的步骤。

在这些代码中，图像从名为 picture.raw 的文件加载，该文件与示例一起位于附带磁盘上。

## 3.4.8. 内核

本示例中的内核用于处理图像以产生镜头效果。在每个帧中，整个图像都会被处理。镜头效果的算法非常简单。普通 CPU 可能可以实时计算它，但这只是一个示例。

示例中使用的内核显示在清单 3.87 中。此内核使用清单 3.85 和 3.86 中显示的其他函数。使用辅助函数是为了简化和澄清代码。getpixel 返回给定坐标处的像素值。函数 setpixel 设置给定坐标处的像素值

```c
void init() {
    cl_init;
    // the initialization order is important
    initSDL(WIDTH, HEIGHT);
    initOpenGL(WIDTH, HEIGHT);
    initOpenCL();

    myTexture = prepareSharedTexture(WIDTH, HEIGHT);
    size_t size = WIDTH * HEIGHT * 4;
    cl_uchar *bin_data = (cl_uchar *)malloc(size);
    FILE *f = fopen("picture.raw", "rb");
    if (f == NULL) {
        r = fread(bin_data, 1, size, f);
        inputPicture = clCreateBuffer(context,
            CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR, size, bin_data, &r);
        errorCheck(r, "Could not create OpenCL buffer");
        free(bin_data);
    } else {
        printf("Could not open picture.raw\n");
        exit(-1);
    }
}
```

### 清单 3.83：将整个初始化代码汇集在一处的函数 – C 编程语言

```cpp
void init() {
    // the initialization order is important
    initSDL(WIDTH, HEIGHT);
    initOpenGL(WIDTH, HEIGHT);
    initOpenCL();

    myTexture = prepareSharedTexture(WIDTH, HEIGHT);
    std::ifstream imageFile("picture.raw", std::ios::in | std::ios::binary);
    if (imageFile.is_open()) {
        size_t size = WIDTH * HEIGHT * 4;
        cl_uchar *bin_data = new cl_uchar[size];
        imageFile.read((char *)bin_data, size);
        imageFile.close();
        inputPicture = cl::Buffer(context,
            CL_MEM_READ_WRITE | CL_MEM_COPY_HOST_PTR, size, bin_data);
        delete bin_data;
    } else {
        throw cl::Error(-999, "Raw picture file not available");
    }
}
```

### 清单 3.84：将整个初始化代码汇集在一处的函数 – C++ 编程语言

```c
uchar4 getpixel(global uchar4 *data, int w, int h, int x, int y) {
if (x >= w) x = w - 1;
if (y >= h) y = h - 1;
if (x < 0) x = 0;
if (y < 0) y = 0;
return data [y * w + x];
}
```

### 清单 3.85：OpenCL 程序函数 getpixel

```c
void setpixel(global uchar4 *data, int w, int h, int x, int y, uchar4 color) {
if ((x >= w) || (y >= h) || (x < 0) || (y < 0)) return;
data [y * w + x] = color;
}
```

### 清单 3.86：OpenCL 程序函数 setpixel

给定坐标。两个函数都会检查请求的像素是否在图像大小范围内。如果不是，则 getpixel 返回图像中最接近的像素，而 setpixel 直接返回。

清单 3.87 中显示的内核接受以下参数：

- input_buffer – 镜头效果的图像源。
- buffer – 输出缓冲区。结果将写入此缓冲区。在示例中，这指向将显示在屏幕上的纹理数据。
- width – 图像的宽度。
- height – 图像的高度。
- mouse_x – 效果中心的 x 坐标；它等于鼠标 x 坐标。
- mouse_y – 效果中心的 y 坐标；它等于鼠标 y 坐标。

内核使用 OpenCL C 中可用的向量类型。每个内核实例仅计算输出的一个像素。请注意，内核参数与先前章节中介绍的参数没有不同。从内核的角度来看，全局内存只是全局内存。它不区分视频内存或任何其他类型的内存。这允许无缝调整现有内核以用于图形。

## 算法

镜头效果背后的想法是“推回”更靠近效果中心的像素。离中心越远，推回的程度越大。图 3.18 展示了这一想法。

在图 3.18 中，l 是效果中心（鼠标位置）与当前像素之间的距离。请回顾清单 3.87 中的内核。当前

