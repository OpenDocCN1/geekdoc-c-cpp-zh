

## 确定渲染器支持的 OpenGL 功能

使用 OpenGL 的好处之一是它具有可扩展性。扩展通常由一个或多个供应商引入，随后由 OpenGL 工作组接受。有些扩展会从供应商特定的扩展提升为多个供应商共享的扩展，有时甚至会被纳入核心 OpenGL API。扩展使 OpenGL 能够拥抱创新，但要求你验证想要使用的 OpenGL 功能是否可用。

由于扩展可以在供应商级别引入，多个扩展可以提供相同的基本功能。也可能存在功能与供应商特定扩展相似的 ARB 批准扩展。当同一渲染器同时提供这两者时，你的应用程序应优先选择核心功能或 ARB 批准的扩展，而非特定于某个供应商的扩展。这样可以更轻松地透明支持其他供应商的新渲染器。

当特定功能被广泛采用时，ARB 可以将其移入核心 OpenGL API。因此，你想要使用的功能可能作为扩展、作为核心 API 的一部分，或两者兼有。例如，合并纹理环境的功能通过 GL_ARB_texture_env_combine 和 GL_EXT_texture_env_combine 扩展支持，它也是核心 OpenGL 1.3 API 的一部分。虽然每个功能相似，但它们使用不同的语法。你可能需要在多个位置（核心 OpenGL API 或扩展字符串）中检查，以确定特定渲染器是否支持你想要使用的功能。

## 检测功能

OpenGL 有两种命令——属于核心 API 的命令和属于 OpenGL 扩展的命令。你的应用程序首先需要检查核心 OpenGL API 的版本，然后检查可用的扩展。请记住，OpenGL 功能是按渲染器提供的。例如，软件渲染器可能不支持雾效，即使同一系统上由硬件供应商实现的 OpenGL 扩展中提供了雾效。因此，按渲染器检查功能非常重要。

无论检查什么功能，方法都是一样的。你需要两次调用 OpenGL 函数 glGetString。第一次传递 GL_VERSION 常量。该函数返回一个指定 OpenGL 版本的字符串。第二次，传递 GL_EXTENSIONS 常量。该函数返回一个指向扩展名称字符串的指针。扩展名称字符串是当前渲染器支持的 OpenGL 扩展的空格分隔列表。这个字符串可能相当长，因此不要为 glGetString 函数的返回值分配固定长度的字符串。使用指针并就地计算该字符串。

将扩展名称字符串连同你想要检查的扩展名称一起传递给函数 glCheckExtension。glCheckExtension 函数返回一个布尔值，指示该扩展是否可用于当前渲染器。

如果扩展成为核心 OpenGL API 的一部分，OpenGL 将继续导出提升扩展的名称字符串。它还将继续支持在早期版本的 Mac OS X 中导出的任何扩展的先前版本。由于扩展通常不会被移除，你今天用来检查功能的方法在未来版本的 Mac OS X 中仍然有效。

检查功能虽然相当简单，但涉及编写大量代码。检查 OpenGL 功能的最佳方法是实现一个功能检查函数，在程序启动时以及每次渲染器更改时调用它。清单 7-1 显示了一段检查几个扩展的代码片段。每行代码的详细说明将在清单之后给出。

## 清单 7-1 检查 OpenGL 功能

```
GLint maxRectTextureSize;
GLint myMaxTextureUnits;
GLint myMaxTextureSize;
const GLubyte *strVersion;
const GLubyte *strExt;
float myGLVersion;
GLboolean isVAO, isTexLOD, isColorTable, isFence, isShade,
    isTextureRectangle;
strVersion = glGetString (GL_VERSION);
sscanf((char *)strVersion, "%f", &myGLVersion);
strExt = glGetString (GL_EXTENSIONS); // 1
glGetIntegerv(GL_MAX_TEXTURE_UNITS, &myMaxTextureUnits); // 2
glGetIntegerv(GL_MAX_TEXTURE_SIZE, &myMaxTextureSize); // 3
glGetIntegerv(GL_MAX_TEXTURE_SIZE, &myMaxTextureSize); // 4
isVAO =
    glCheckExtension ((const GLubyte*)"GL_APPLE_vertex_array_object",strExt); // 5
isFence = glCheckExtension ((const GLubyte*)"GL_APPLE_fence", strExt); // 6
isShade =
    glCheckExtension ((const GLubyte*)"GL_ARB_shading_language_100", strExt); // 7
isColorTable =
    glCheckExtension ((const GLubyte*)"GL_SGI_color_table", strExt) ||
    glCheckExtension ((const GLubyte*)"GL_ARB_Imaging", strExt); // 8
isTexLOD =
    glCheckExtension ((const GLubyte*)"GL_SGIS_texture_lod", strExt) ||
    (myGLVersion >= 1.2); // 9
isTextureRectangle = glCheckExtension ((const GLubyte*)
    "GL_EXT_texture_rectangle", strExt);
if (isTextureRectangle)
    glGetIntegerv (GL_MAX_RECTANGLE_TEXTURE_SIZE_EXT, &maxRectTextureSize);
else
    maxRectTextureSize = 0; // 10
```

代码的作用如下：

- 1. 获取指定 OpenGL 版本的字符串。
- 2. 获取扩展名称字符串。
- 3. 调用 OpenGL 函数 glGetIntegerv 获取传递给它的属性值，在此例中为最大纹理单元数量。
- 4. 获取最大纹理大小。
- 5. 检查是否支持顶点数组对象。
- 6. 检查 Apple 围栏扩展。
- 7. 检查是否支持 OpenGL 着色语言 1.0 版本。
- 8. 检查 RGBA 格式颜色查找表支持。在此例中，代码需要检查供应商特定字符串和 ARB 字符串。如果其中任何一个存在，则该功能受支持。
- 9. 检查与纹理细节级别参数（LOD）相关的扩展。在此例中，代码需要检查供应商特定字符串和 OpenGL 版本。如果供应商字符串存在或 OpenGL 版本大于或等于 1.2，则该功能受支持。
- 10. 获取矩形纹理的 OpenGL 限制。对于某些扩展（例如矩形纹理扩展），仅检查功能是否受支持可能不够。你可能还需要检查限制。你可以使用 glGetIntegerv 和相关函数（glGetBooleanv、glGetDoublev、glGetFloatv）来获取各种参数值。

你可以扩展此示例，为你的应用程序创建一个全面的功能检查例程。有关更多详细信息，请参阅 Cocoa OpenGL 示例应用程序中的 GLCheck.c 文件。

清单 7-2 中的代码展示了查询当前渲染器的一种方法。它使用可以从 Cocoa 应用程序调用的 CGL API。实际上，你需要遍历所有显示器以及每个显示器上的所有渲染器，才能了解特定系统上可用的 OpenGL 功能的真实情况。你还需要在显示器列表或显示器配置发生变化时更新功能快照。

## 清单 7-2 设置有效的渲染上下文以获取渲染器功能信息

```
#include <OpenGL/OpenGL.h>
#include <ApplicationServices/ApplicationServices.h>
CGDirectDisplayID display = CGMainDisplayID (); // 1
CGOpenGLDisplayMask myDisplayMask = CGDisplayIDToOpenGLDisplayMask (display); // 2
{ // Check capabilities of display represented by display mask
CGLPixelFormatAttribute attribs[] = { kCGLPFAOpenGLProfile,
myDisplayMask,
0}; // 3
CGLPixelFormatObj pixelFormat = NULL;
GLint numPixelFormats = 0;
CGLContextObj myCGLContext = 0;
CGLContextObj cur_ctx = CGLGetCurrentContext (); // 4
CGLChoosePixelFormat (attribs, &pixelFormat, &numPixelFormats); // 5
if (pixelFormat) {
CGLCreateContext (pixelFormat, NULL, &myCGLContext); // 6
CGLDestroyPixelFormat (pixelFormat); // 7
CGLSetCurrentContext (myCGLContext); // 8
if (myCGLContext) {
// Check for capabilities and functionality here
} // 9
CGLDestroyContext (myCGLContext);
CGLSetCurrentContext (cur_ctx); // 10
}
```

