

```c
void lens(cl_int x, cl_int y) {
    cl_int w = WIDTH, h = HEIGHT;
// (1)
acquireFromGLtoCL(myTexture);
// (2)
size_t global_size[] = { w, h };
clSetKernelArg(lensEffectKernel, 0, sizeof(cl_mem), &inputPicture);
clSetKernelArg(lensEffectKernel, 1, sizeof(cl_mem), &myTexture.cl_tex_buffer);
clSetKernelArg(lensEffectKernel, 2, sizeof(cl_float), &w);
clSetKernelArg(lensEffectKernel, 3, sizeof(cl_float), &h);
clSetKernelArg(lensEffectKernel, 4, sizeof(cl_float), &x);
clSetKernelArg(lensEffectKernel, 5, sizeof(cl_float), &y);
clEnqueueNDRangeKernel(queue, lensEffectKernel,
    2, NULL, global_size, NULL, 0, NULL, NULL);
// (3)
acquireFromCLtoGL(myTexture);
}
```

### 列表 3.92：镜头效果的执行 – C 示例

```c
void lens(cl_int x, cl_int y) {
// (1)
    acquireFromGLtoCL(myTexture);
// (2)
    lensEffectKernel.setArg(0, inputPicture);
    lensEffectKernel.setArg(1, myTexture.cl_tex_buffer);
    lensEffectKernel.setArg(2, WIDTH);
    lensEffectKernel.setArg(3, HEIGHT);
    lensEffectKernel.setArg(4, x);
    lensEffectKernel.setArg(5, y);
    queue.enqueueNDRangeKernel(lensEffectKernel,
        cl::NullRange, cl::NDRange(WIDTH, HEIGHT), cl::NullRange);
// (3)
    acquireFromCLtoGL(myTexture);
}
```

### 列表 3.93：镜头效果的执行 – C++ 示例

### 3.4.11. 结果显示

OpenGL 状态元素之一是当前纹理。此纹理随后映射到 3D 或 2D 对象。将纹理绑定为当前纹理的常用方式如列表 3.94 所示。将 PBO 绑定到纹理的函数如列表 3.95 所示。该函数对 C 和 C++ 源代码均有效，因为它仅使用 OpenGL API。该函数取代了绑定纹理的常用方式。

列表 3.95 中函数执行的第一个操作是将像素缓冲区对象绑定为当前缓冲区。第二步是绑定当前纹理对象。这是使用 glBindTexture 完成的。请注意，这两个步骤可以按不同顺序执行。重要的是同时选择两者——像素缓冲区对象和纹理。当两个对象都绑定后，函数 glTexSubImage2D

```c
glBindTexture(GL_TEXTURE_2D, gl_texture_id);
```

### 列表 3.94：将 OpenGL 纹理绑定为当前纹理。

```c
void bindAsCurrentTexture(TextureBufferShared t) {
// Now the texture must be selected
glBindBuffer(GL_PIXEL_UNPACK_BUFFER_ARB, t.gl_buffer_id);
glBindTexture(GL_TEXTURE_2D, t.gl_texture_id);
// Select texture image source
glTexSubImage2D(GL_TEXTURE_2D, 0, 0, 0,
t.width, t.height, GL_RGBA, GL_UNSIGNED_BYTE, 0);
}
```

### 列表 3.95：使用 PBO 作为纹理的像素源。

```c
void draw() {
bindAsCurrentTexture(myTexture);
glBegin(GL_QUADS);
glTexCoord2i(0, 0); glVertex3f(0.f, 0.f, 0.0f);
glTexCoord2i(1, 0); glVertex3f(WIDTH, 0, 0);
glTexCoord2i(1, 1); glVertex3f(WIDTH, HEIGHT, 0);
glTexCoord2i(0, 1); glVertex3f(0, HEIGHT, 0);
glEnd();
}
```

### 列表 3.96：使用 OpenCL 内核生成的纹理绘制正方形的函数。

可以以不同于常规的方式运行。现在 **glTexSubImage2D** 将纹理的像素源选择为来自 PBO。此函数的最后一个参数不再是指用于解包像素的客户端内存指针；现在，它是 PBO 中的偏移量。在示例中，它是 0。

```c
void glTexSubImage2D ( GLenum target, GLint level, GLint xoffset,
GLint yoffset, GLsizei width, GLsizei height, GLenum format,
GLenum type, const GLvoid *data );
```

该函数指定二维纹理子图像。

显示图像的函数如列表 3.96 所示，适用于示例的 C 和 C++ 版本。该函数使用列表 3.95 中的函数来选择当前纹理。

绑定纹理后，此函数开始绘制正方形。OpenGL 按顺序操作，因此状态更改在被更改前保持有效。这里，它首先初始化绘制四边形；然后设置顶点的连续坐标和

```c
void mainLoop() {
 int quit = 0;
 SDL_Event event;
 int x = 0, y = 0;

 while (!quit) {
   while (SDL_PollEvent(&event)) {
     switch (event.type) {
       case SDL_KEYDOWN:
         if (event.key.keysym.sym == 27) quit = 1;
         break;
       case SDL_MOUSEMOTION:
         x = event.motion.x;
         y = event.motion.y;
         break;
       case SDL_QUIT:
         quit = 1;
         break;
     }
   }
   lens(x, y);
   draw();
   SDL_GL_SwapBuffers();
   SDL_Delay(10);
   glFinish();
 }
}
```

### 列表 3.97：主循环。消息处理和结果显示

纹理上的相应坐标。请注意，纹理上的坐标范围从 0 到 1。它是实数值，因此也接受分数。

请注意，使用共享缓冲区只会增加少量额外代码。纹理绑定只需增加两个函数调用，因此这种技术在实现上非常有用且成本低廉。

### 3.4.12. 消息处理

最后一个元素是主循环。这是处理用户命令并连续调用显示图像的地方。该函数如列表 3.97 所示，适用于 C 和 C++。

x 和 y 变量存储当前鼠标光标坐标。该函数的循环执行以下操作：

首先，它检查用户事件。自上次检查以来可能出现了不止一个事件，因此这是在循环中完成的。事件使用 SDL 函数 SDL_PollEvent 接收。如果鼠标移动，则更新当前鼠标坐标，以便效果可以正确计算。

下一步是执行在等于鼠标坐标的坐标处计算镜头效果的内核。这将调用列表 3.92 中描述的函数。

SDL_PollEvent

```c
int SDL_PollEvent ( SDL_Event *event );
```

轮询当前待处理的事件。

SDL_GL_SwapBuffers

```c
void SDL_GL_SwapBuffers ( void );
```

交换 OpenGL 帧缓冲区/更新显示。

```c
void deletePixelBufferObject(GLuint* pbo) {
  glBindBuffer(GL_ARRAY_BUFFER, *pbo);
  glDeleteBuffers(1, pbo);
  *pbo = 0;
}
```

### 列表 3.98：释放 OpenGL 像素对象缓冲区。

然后绘制正方形，使用计算结果。函数 draw 可见于列表 3.96。命令 SDL_GL_SwapBuffers 导致 OpenGL 交换缓冲区。这意味着后缓冲区（即图像渲染的目标缓冲区）现在变为前缓冲区（即当前显示的缓冲区）。基本上，这意味着绘制结果出现在屏幕上。函数 SDL_Delay 使进程休眠给定的毫秒数，以限制资源使用。可以不带延迟地循环，但差异不可见。最后一条命令 – glFinish – 用于将当前进程与 OpenGL 同步。它确保在此点，所有 OpenGL 操作都已完成。

glFinish

```c
void glFinish ( void );
```

此函数阻塞，直到所有 GL 执行完成

### 3.4.13. 清理

OpenGL 像素缓冲区对象的清理代码可见于列表 3.98。该代码对应用程序的 C 和 C++ 版本均有效。第一个操作使用 glBindBuffer 选择当前缓冲区。下一个操作 – glDeleteBuffers – 释放变量 pbo 指向的缓冲区。它与当前选定的缓冲区相同，因此结果是释放缓冲区，并恢复为纹理加载的客户端内存使用。

释放共享纹理所使用资源的函数分别在列表 3.99 和 3.100 中显示，适用于 C 和 C++。

第一条指令释放 OpenCL 内存对象。对于 C 版本，这是通过调用 clReleaseMemObject 函数完成的。C++ 版本在对象没有引用时静默调用

```c
void releaseTexture(TextureBufferShared t) {
    clReleaseMemObject(t.cl_tex_buffer);
    deletePixelBufferObject(&t.gl_tex_buffer_id);
    glBindTexture(GL_TEXTURE_2D, 0);
    glDeleteTextures(1, &t.gl_texture_id);
}
```

### 列表 3.99：释放 OpenGL 和 OpenCL 对象 – C 示例

```c
void releaseTexture(TextureBufferShared &t) {
    t.cl_tex_buffer = cl::Memory();
    deletePixelBufferObject(&t.gl_tex_buffer_id);
    glBindTexture(GL_TEXTURE_2D, 0);
    glDeleteTextures(1, &t.gl_texture_id);
}
```

### 列表 3.100：释放 OpenGL 和 OpenCL 对象 – C++ 示例

```c
void releaseSDL() {
    // release SDL
    SDL_FreeSurface(screen);
    SDL_Quit();
}
```

### 列表 3.101：释放 SDL 窗口和库。

当对象没有引用时调用此函数，因此将 CL 缓冲区设置为空会导致释放内存对象。

下一步是使用先前描述的函数删除 PBO。

然后，通过函数 glBindTexture 将当前纹理设置为无。ID 等于零的纹理是默认空纹理。

最后一步是释放纹理名称（ID）。函数 glDeleteTextures 删除纹理并释放它们使用的资源。

```c
void glDeleteTextures ( GLsizei n, const GLuint * textures );
```

此函数删除指定名称的纹理。

OpenCL 的清理代码基本上与本书中介绍的其他每个 OpenCL 应用程序非常相似。它包括释放内存缓冲区、内核、命令队列和上下文。

SDL 的清理代码和 OpenGL 上下文的释放可见于列表 3.101，适用于 C 和 C++。函数 SDL_FreeSurface 销毁窗口和 OpenGL 上下文。下一条命令 – SDL_Quit – 释放 SDL 使用的资源。

